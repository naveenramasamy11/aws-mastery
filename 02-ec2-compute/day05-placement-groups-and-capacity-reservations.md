# ☁️ Placement Groups & Capacity Reservations — AWS Mastery

> **Three replicas on three instances is not high availability if all three share one rack.**

---

## 📖 Concept

EC2 hides the physical world so well that it is easy to forget there is one. Your instances sit on hosts, hosts sit in racks, and a rack has its own power and network. By default EC2 tries to spread your instances out, but it gives no guarantee, and it will not tell you when two of your three etcd members landed on the same rack. Placement groups are how you turn that hope into a constraint.

There are three strategies and they solve opposite problems. **Cluster** packs instances close together inside one Availability Zone for low latency and high per-flow bandwidth, which suits HPC and distributed training. **Spread** puts each instance on distinct hardware, with a limit of seven running instances per AZ per group, which suits small critical sets such as quorum members. **Partition** splits the group into up to seven partitions per AZ that share no racks with each other, and it tells you which partition each instance is in. That last detail makes it the right fit for Kafka, Cassandra and HDFS, because those systems can use the partition number as rack awareness.

Placement says *where*. It says nothing about *whether*. Every placement constraint shrinks the pool of hardware that can satisfy your launch, so tightly placed workloads are the ones most likely to meet `InsufficientInstanceCapacity`. That is where **On-Demand Capacity Reservations** (ODCRs) come in. An ODCR holds capacity for a specific instance type, platform and AZ, and you pay the On-Demand rate for it whether or not anything is running in it.

The point that trips people up is that a Savings Plan is a *discount* and an ODCR is a *guarantee*. Neither gives you the other, but they stack: Savings Plans and Regional Reserved Instance discounts apply to the usage of an ODCR, including its unused part. For a migration cutover weekend, a short-lived ODCR is among the cheapest insurance you can buy.

---

## 🏗️ Architecture Snapshot

```
  CLUSTER (one AZ, packed)        SPREAD (max 7 running per AZ)

  +--------------------+          rack 1    rack 2    rack 3
  | i1 i2 i3 i4        |          +----+    +----+    +----+
  | i5 i6 i7 i8        |          | i1 |    | i2 |    | i3 |
  +--------------------+          +----+    +----+    +----+
  low latency, one blast radius   one rack lost = one instance lost


  PARTITION (up to 7 partitions per AZ, many instances in each)

  partition 1        partition 2        partition 3
  +-------------+    +-------------+    +-------------+
  | broker 1    |    | broker 2    |    | broker 3    |
  | broker 4    |    | broker 5    |    | broker 6    |
  +-------------+    +-------------+    +-------------+
   own racks          own racks          own racks
        |                  |                  |
        +--- broker.rack = partition number --+
             Kafka then keeps replicas apart


  Who answers which question?

  Placement group ......... WHERE does it run?
  Capacity Reservation .... WILL it launch?
  Savings Plan / RI ....... WHAT does it cost?
```

---

## 💡 Real-World Use Cases

- **Self-managed Kafka migrated from on-premises:** Brokers go into a three-partition group and `broker.rack` is set from the partition number. Losing a rack then costs one replica of each topic partition, not two.
- **Quorum systems on EC2:** Three or five members of etcd, Consul or ZooKeeper sit in a spread group, so that one hardware failure can never remove the majority.
- **Cutover weekend insurance:** The target instance types for a 60-server wave are reserved in the target AZ on Friday, released on Monday, and nobody has to explain why server 47 would not start at 3 AM.

---

## 🔧 AWS CLI & Console Examples

### Create the three types

```bash
aws ec2 create-placement-group --group-name hpc-cluster-a \
  --strategy cluster --region ap-south-1

aws ec2 create-placement-group --group-name kafka-partitions \
  --strategy partition --partition-count 3 --region ap-south-1

aws ec2 create-placement-group --group-name etcd-spread \
  --strategy spread --spread-level rack --region ap-south-1
```

Placement groups are free. You pay only for what runs in them.

### Launch into a specific partition

```bash
aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64 \
  --instance-type r7g.2xlarge \
  --count 1 \
  --subnet-id subnet-0abc1234 \
  --placement GroupName=kafka-partitions,PartitionNumber=1
```

### Read the partition number from inside the instance

```bash
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H 'X-aws-ec2-metadata-token-ttl-seconds: 300')
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/placement/partition-number
# 1
# Feed this straight into server.properties as broker.rack
```

If the group spans several AZs, use the AZ and the partition together (`ap-south-1a-1`), because partition 1 exists in every AZ.

### See the whole layout from outside

```bash
aws ec2 describe-instances \
  --filters Name=placement-group-name,Values=kafka-partitions \
  --query 'Reservations[].Instances[].{Id:InstanceId,AZ:Placement.AvailabilityZone,Partition:Placement.PartitionNumber}' \
  --output table
```

### Move an existing instance into a group

```bash
aws ec2 stop-instances --instance-ids i-0123456789abcdef0
aws ec2 wait instance-stopped --instance-ids i-0123456789abcdef0
aws ec2 modify-instance-placement \
  --instance-id i-0123456789abcdef0 \
  --group-name hpc-cluster-a
aws ec2 start-instances --instance-ids i-0123456789abcdef0
# To remove it from the group, do the same with --group-name ""
```

### Reserve capacity with an end date

```bash
aws ec2 create-capacity-reservation \
  --instance-type m7i.2xlarge \
  --instance-platform Linux/UNIX \
  --availability-zone ap-south-1a \
  --instance-count 20 \
  --instance-match-criteria targeted \
  --end-date-type limited \
  --end-date 2027-01-31T18:30:00Z

# targeted = only launches that name this reservation can use it
# open     = any matching instance in the account uses it automatically
# --end-date is UTC: 18:30Z is midnight IST
```

### Find reservations you are paying for and not using

```bash
aws ec2 describe-capacity-reservations \
  --filters Name=state,Values=active \
  --query 'CapacityReservations[?AvailableInstanceCount>`0`].{Id:CapacityReservationId,Type:InstanceType,Total:TotalInstanceCount,Idle:AvailableInstanceCount}' \
  --output table
```

### Terraform: spread group and targeted reservation

```hcl
resource "aws_placement_group" "etcd" {
  name         = "etcd-spread"
  strategy     = "spread"
  spread_level = "rack"
}

resource "aws_ec2_capacity_reservation" "wave3" {
  instance_type           = "m7i.2xlarge"
  instance_platform       = "Linux/UNIX"
  availability_zone       = "ap-south-1a"
  instance_count          = 20
  instance_match_criteria = "targeted"
  end_date_type           = "limited"
  end_date                = "2027-01-31T18:30:00Z"

  tags = { MigrationWave = "Wave3" }
}

resource "aws_launch_template" "wave3" {
  name_prefix   = "wave3-"
  instance_type = "m7i.2xlarge"

  capacity_reservation_specification {
    capacity_reservation_target {
      capacity_reservation_id = aws_ec2_capacity_reservation.wave3.id
    }
  }

  metadata_options {
    http_tokens = "required"
  }
}
```

---

## 🔐 Security Best Practices

- **Restrict who can create reservations:** `ec2:CreateCapacityReservation` starts On-Demand billing with no instance running. Outside a platform role, deny it with an SCP or a permissions boundary.
- **Treat shared groups and reservations as access grants:** Both can be shared through AWS RAM. Share to a specific OU or account, and review the share when the project ends.
- **Keep IMDSv2 required on rack-aware nodes:** Reading the partition number needs instance metadata, which is no reason to loosen `HttpTokens=required`. The token call above is all it takes.
- **Do not confuse placement with tenancy:** A spread group separates *your* instances from each other. It does not isolate you from other customers. If a compliance rule asks for that, you need Dedicated Instances or Dedicated Hosts.

---

## 😄 Funny Things to Try

> *These are real commands that do unexpected/surprising/amusing things — always safe, always educational.*

```bash
# Ask AWS roughly where your servers sit relative to each other
aws ec2 describe-instance-topology \
  --group-names hpc-cluster-a \
  --query 'Instances[].{Id:InstanceId,Nodes:NetworkNodes}'
# The last network node in each list is the closest one to the instance.
# Two instances with the same last node are practically roommates.
# (Works for supported instance types only, mostly HPC and accelerated ones.)

# List every instance type that speaks EFA, the "skip the kernel" network
aws ec2 describe-instance-types \
  --filters Name=network-info.efa-supported,Values=true \
  --query 'sort(InstanceTypes[].InstanceType)' --output text | tr '\t' '\n' | wc -l

# Find placement groups that contain nothing at all
for g in $(aws ec2 describe-placement-groups --query 'PlacementGroups[].GroupName' --output text); do
  n=$(aws ec2 describe-instances --filters Name=placement-group-name,Values=$g \
      --query 'length(Reservations[].Instances[])')
  [ "$n" = "0" ] && echo "$g: an exclusive club with no members"
done
```

---

## ⚠️ Gotchas & Tricky Bits

- **Spread groups stop at seven per AZ:** The eighth instance in the same AZ fails to launch. An Auto Scaling group using a spread group quietly inherits that ceiling, and you find out during a scale-out.
- **Grow a cluster group in one launch, with one instance type:** Adding instances later, or mixing types, raises the chance of a capacity error. If it happens, stopping and starting every instance in the group can move them all to hardware with enough room.
- **Cluster groups trade away availability on purpose:** Everything is in one AZ and close together. Never put your only copy of anything there.
- **An idle ODCR costs the same as a running instance:** There is no discount for emptiness. Always set an end date or a utilisation alarm.
- **A match needs every attribute:** Type, platform, AZ and tenancy must all agree. `Linux/UNIX` and `Red Hat Enterprise Linux` are different platforms, so migrated RHEL servers walk straight past a plain Linux reservation.
- **Pro Tip:** Within one AZ, traffic outside a cluster group is normally limited to 5 Gbps per flow, and inside one it is 10 Gbps. If a single-stream copy stays stuck at exactly 5 Gbps on a 50 Gbps instance, nothing is broken. Use more parallel streams, a cluster group, or ENA Express on supported types.

---

## 📸 Console Walkthrough

> *Step-by-step console path with what to look for at each step.*

1. **Navigate to:** `AWS Console → EC2 → Network & Security → Placement Groups`
2. **Look for:** The `Strategy` and `State` columns, then choose **Create placement group**.
3. **Key field:** `Number of partitions` — match this to your replication factor. Three replicas need at least three partitions.
4. **Common mistake here:** Choosing `Cluster` because the name sounds like "Kafka cluster" or "EKS cluster". It means physically close together, which is the opposite of what those want.
5. **Then go to:** `EC2 → Instances → Capacity Reservations` and check the `Available capacity` column for anything idle.
6. **Confirm with CLI:**
   ```bash
   aws ec2 describe-placement-groups \
     --query 'PlacementGroups[].{Name:GroupName,Strategy:Strategy,Partitions:PartitionCount,State:State}'
   ```

---

## 🔗 Related Services

| Service | Why it connects |
|---------|-----------------|
| EC2 Auto Scaling | Launches into placement groups and reservations through launch templates |
| AWS Resource Access Manager | Shares reservations and placement groups across accounts |
| Savings Plans | Discounts the ODCR usage, but guarantees no capacity |
| AWS Application Migration Service | Cutover launches benefit from reserved target capacity |

---

*Part of the [AWS Mastery](https://github.com/naveenramasamy11/aws-mastery) series.*
