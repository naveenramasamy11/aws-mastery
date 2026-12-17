# ☁️ ElastiCache, Valkey & Caching Patterns — AWS Mastery

> **A cache makes a fast system faster. It also makes a slow database invisible, right up to the minute the cache restarts.**

---

## 📖 Concept

A cache is usually added in a hurry. The database is struggling, somebody puts Redis in front of it, latency drops, and the team moves on. A year later the cache is no longer an optimisation. The database has been sized for the 5% of reads that miss, and if the cache goes away the other 95% arrive all at once. At that point the cache is a production dependency, and it deserves the same design attention as the database behind it.

ElastiCache runs three engines. **Memcached** is a simple multi-threaded key-value store with no replication and no persistence. **Redis OSS** added data structures, replication and failover, and was the default choice for years. **Valkey** is the open source fork that began in 2024, after Redis changed its licence. It speaks the same protocol, works with existing clients, and is where AWS puts new features. It is also cheaper: compared with the other engines on ElastiCache, AWS prices Valkey 20% lower for nodes and 33% lower for serverless. For new work, Valkey is the natural default.

You also choose between two ways of running it. **Serverless** has no nodes to size, and you pay for data stored plus processing units. **Node-based** clusters give you full control, reserved pricing, and lower cost for steady loads, and in return you own the sharding, the replicas and the memory headroom.

The harder part is the caching *pattern*. With **cache-aside**, the application checks the cache, reads the database on a miss, and stores the result. It is simple and it tolerates cache failure, but it can serve stale data. With **write-through**, every write updates both stores, so reads are fresh, at the price of caching things nobody reads. Most systems use cache-aside with a TTL, and then need to deal with what happens when a popular key expires and a thousand requests miss together.

---

## 🏗️ Architecture Snapshot

```
  Cache-aside read path

  App (EKS pods)
     |
     |  1. GET product:42
     v
  +-------------------------------------------------+
  |  ElastiCache for Valkey (cluster mode, TLS)     |
  |                                                 |
  |   shard 1                    shard 2            |
  |   primary (AZ-a)             primary (AZ-b)     |
  |   replica (AZ-b)             replica (AZ-a)     |
  +-------------------------------------------------+
     |
     |  2. miss
     v
  Aurora  --> 3. row --> app --> 4. SET product:42 EX 300+jitter


  The stampede, and the fix

  hot key expires                 hot key expires
   1000 requests miss              1000 requests miss
   1000 database queries           1 gets the lock -> 1 query
   database falls over             999 wait briefly, then hit
```

---

## 💡 Real-World Use Cases

- **Session store during a web tier migration:** Moving sessions from local memory to ElastiCache lets old VMs and new EKS pods serve the same user, so cutover does not log everybody out.
- **Shielding a legacy database:** A catalogue that is read ten thousand times for every change gets a five-minute TTL, and the planned database upsize is cancelled.
- **Rate limiting and leaderboards:** Atomic counters and sorted sets solve in one command what would take a locking transaction in SQL.

---

## 🔧 AWS CLI & Console Examples

### Create a custom parameter group first

```bash
aws elasticache create-cache-parameter-group \
  --cache-parameter-group-name orders-valkey8 \
  --cache-parameter-group-family valkey8 \
  --description "Orders cache" --region ap-south-1

aws elasticache modify-cache-parameter-group \
  --cache-parameter-group-name orders-valkey8 \
  --parameter-name-values ParameterName=maxmemory-policy,ParameterValue=allkeys-lfu \
                          ParameterName=cluster-enabled,ParameterValue=yes
# The default policy is volatile-lru, which only evicts keys that have a TTL.
```

### Create a node-based cluster across AZs

```bash
aws elasticache create-replication-group \
  --replication-group-id orders-cache \
  --replication-group-description "Orders cache" \
  --engine valkey --engine-version 8.0 \
  --cache-parameter-group-name orders-valkey8 \
  --cache-node-type cache.r7g.large \
  --num-node-groups 2 --replicas-per-node-group 1 \
  --automatic-failover-enabled --multi-az-enabled \
  --transit-encryption-enabled --at-rest-encryption-enabled \
  --cache-subnet-group-name data-subnets \
  --security-group-ids sg-0abc1234 \
  --snapshot-retention-limit 7
```

Newer Valkey versions are available too. List them before you pin one:

```bash
aws elasticache describe-cache-engine-versions --engine valkey \
  --query 'CacheEngineVersions[].[EngineVersion,CacheParameterGroupFamily]' --output table
```

### Or go serverless, with a spending limit

```bash
aws elasticache create-serverless-cache \
  --serverless-cache-name sessions \
  --engine valkey \
  --cache-usage-limits 'DataStorage={Maximum=10,Unit=GB},ECPUPerSecond={Maximum=15000}' \
  --security-group-ids sg-0abc1234 \
  --subnet-ids subnet-0aaa1111 subnet-0bbb2222
```

### Move an existing Redis OSS cluster to Valkey

```bash
aws elasticache modify-replication-group \
  --replication-group-id legacy-redis \
  --engine valkey --engine-version 8.0 \
  --cache-parameter-group-name default.valkey8 \
  --apply-immediately
# An in-place upgrade. For a cluster-mode-enabled group, use
# default.valkey8.cluster.on. Test with a restored snapshot first.
```

### Log in with IAM instead of a shared password

```bash
aws elasticache create-user \
  --user-id orders-app --user-name orders-app \
  --engine valkey \
  --authentication-mode Type=iam \
  --access-string 'on ~orders:* +@read +@write +@connection'

aws elasticache create-user-group \
  --user-group-id orders-ug --engine valkey --user-ids orders-app

aws elasticache modify-replication-group \
  --replication-group-id orders-cache \
  --user-group-ids-to-add orders-ug --apply-immediately
# For IAM users, the user id and user name must be identical.
```

### Cache-aside with jitter and a stampede lock

```python
import json
import random
import time

import valkey

r = valkey.ValkeyCluster(
    host="clustercfg.orders-cache.abc123.aps1.cache.amazonaws.com",
    port=6379, ssl=True, decode_responses=True,
    socket_timeout=0.2, socket_connect_timeout=0.5,
)


def get_product(pid, load_from_db):
    key = f"orders:product:{pid}"
    try:
        hit = r.get(key)
        if hit is not None:
            return json.loads(hit)
        # Only one caller gets to rebuild a missing key
        if not r.set(f"{key}:lock", "1", nx=True, ex=5):
            time.sleep(0.05)
            hit = r.get(key)
            if hit is not None:
                return json.loads(hit)
    except valkey.exceptions.ValkeyError:
        return load_from_db(pid)   # a cache outage must not be an outage

    value = load_from_db(pid)
    try:
        r.set(key, json.dumps(value), ex=300 + random.randint(0, 60))
    except valkey.exceptions.ValkeyError:
        pass
    return value
```

The short timeouts matter as much as the lock. A cache that answers in five seconds is worse than no cache.

### Rehearse a failover

```bash
aws elasticache test-failover \
  --replication-group-id orders-cache --node-group-id 0001

aws elasticache describe-events --source-type replication-group \
  --source-identifier orders-cache --duration 60 \
  --query 'Events[].[Date,Message]' --output table
```

---

## 🔐 Security Best Practices

- **Turn on TLS when you create the cluster:** Adding in-transit encryption later is possible, but it goes through a `preferred` mode and a client rollout. At creation it is one flag.
- **Scope each application to a key prefix:** The access string `~orders:*` stops one service from reading the sessions of another on a shared cluster.
- **Remove dangerous commands from application users:** Append `-@dangerous` so a bug cannot run `FLUSHALL` or `KEYS *` in production.
- **Allow access from security groups, not CIDR ranges:** Open 6379 only to the group attached to your workers. Serverless caches also use port 6380 for reader connections.

---

## 😄 Funny Things to Try

> *These are real commands that do unexpected/surprising/amusing things — always safe, always educational.*

```bash
# Ask Valkey to draw you a picture (from a host that can reach the cache)
valkey-cli --tls -h $CACHE_HOST LOLWUT
# An actual built-in command whose only purpose is art.

# Find the one key that is bigger than your career
valkey-cli --tls -h $CACHE_HOST --bigkeys
# It uses SCAN, so it is safe to run. Unlike KEYS *, which is how legends end.

# Which caches still run the old engine at the old price?
aws elasticache describe-replication-groups \
  --query 'ReplicationGroups[?Engine==`redis`].[ReplicationGroupId,CacheNodeType]' \
  --output table
```

---

## ⚠️ Gotchas & Tricky Bits

- **`volatile-lru` with no TTLs means out-of-memory errors:** If nothing has an expiry, nothing can be evicted, and writes start to fail when memory is full. Set TTLs, or use an `allkeys-*` policy.
- **Watch `EngineCPUUtilization`, not `CPUUtilization`:** Commands run on one main thread. On a four-core node, a saturated engine shows up as a relaxed 25% overall CPU.
- **Failover loses recent writes:** Replication is asynchronous. Never keep the only copy of something important here. Use MemoryDB if you need a durable store with the same API.
- **Clients remember dead primaries:** Connect to the configuration or primary endpoint, never to a node address, and keep the JVM DNS cache TTL short.
- **Multi-key commands need a shared slot:** In cluster mode, `MGET a b` across slots returns `CROSSSLOT`. Put a hash tag in related keys, such as `{user42}:cart` and `{user42}:profile`.
- **Scaling out will not fix a hot key:** One key lives on one shard. Add a small in-process cache, or split the key into several copies.
- **Pro Tip:** Once a quarter, work out what would happen to the database if the hit rate dropped to zero for ten minutes. If the answer is "it would fall over", you need a warm-up plan and load shedding, not a bigger cache.

---

## 📸 Console Walkthrough

> *Step-by-step console path with what to look for at each step.*

1. **Navigate to:** `AWS Console → ElastiCache → Valkey caches → Create cache`
2. **Look for:** `Deployment option`. Choose serverless for unpredictable load, or node-based for steady load and reserved pricing.
3. **Key field:** `Multi-AZ` together with `Auto-failover` — enable both, with at least one replica per shard.
4. **Common mistake here:** Accepting the default parameter group. You cannot edit it, so changing a single parameter later means moving to a new group.
5. **After creation:** Open the `Metrics` tab and create alarms on `DatabaseMemoryUsagePercentage`, `Evictions` and `EngineCPUUtilization`.
6. **Confirm with CLI:**
   ```bash
   aws elasticache describe-replication-groups \
     --replication-group-id orders-cache \
     --query 'ReplicationGroups[0].{Engine:Engine,MultiAZ:MultiAZ,Failover:AutomaticFailover,TLS:TransitEncryptionEnabled}'
   ```

---

## 🔗 Related Services

| Service | Why it connects |
|---------|-----------------|
| Amazon Aurora / RDS | The system of record whose load the cache absorbs |
| Amazon DynamoDB Accelerator (DAX) | The built-in caching option when the database is DynamoDB |
| Amazon MemoryDB | The same API with durable, multi-AZ storage |
| Amazon CloudFront | Caches whole responses one layer earlier, closer to users |

---

*Part of the [AWS Mastery](https://github.com/naveenramasamy11/aws-mastery) series.*
