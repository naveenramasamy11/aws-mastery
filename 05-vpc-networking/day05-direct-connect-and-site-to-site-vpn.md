# ☁️ Direct Connect & Site-to-Site VPN — AWS Mastery

> **A backup VPN that has never carried production traffic is a theory, not a backup.**

---

## 📖 Concept

Every migration runs over a network link, and that link is usually the item with the longest lead time in the plan. Direct Connect (DX) gives you a private circuit into AWS with steady latency and lower data transfer rates, but it involves cross-connects, carriers and paperwork that take weeks or months. Site-to-Site VPN runs over the internet and can be up the same afternoon. Mature designs use both: VPN to start, DX once it arrives, then VPN again as the failover path.

The vocabulary is half the battle. A DX **connection** is the physical port. On top of it you create **virtual interfaces (VIFs)**, each with its own VLAN and BGP session. A *private* VIF reaches VPCs through virtual private gateways, a *transit* VIF reaches Transit Gateways, and a *public* VIF reaches AWS public endpoints such as S3. Between the VIF and your VPCs sits a **Direct Connect gateway**, which is a global object. One circuit in Mumbai can therefore reach a Transit Gateway in Singapore.

BGP makes the failover decisions, so it pays to know what it prefers. The longest prefix always wins. When a Transit Gateway learns the *same* prefix from both DX and VPN, it prefers the Direct Connect path. That covers traffic leaving AWS. Traffic leaving your data centre is decided by *your* routers, and if nobody sets local preference there, you get asymmetric routing: out over one path and back over the other, with a stateful firewall in the middle dropping half of it.

The last piece is detection time. Without help, BGP needs its hold timer to expire before it declares a path dead, and with AWS defaults that is around 90 seconds. Bidirectional Forwarding Detection (BFD) brings it under a second. AWS has it enabled on its side of every VIF, but it does nothing until you configure it on yours.

---

## 🏗️ Architecture Snapshot

```
  On-premises                                        AWS ap-south-1

  +-----------+   DX location A   +--------------+
  | Router 1  |===================| Transit VIF 1|---+
  | AS 65010  |   10 Gbps         +--------------+   |
  +-----+-----+                                      v
        |                                     +-------------+
        | iBGP                                | DX Gateway  |
        |                                     | AS 64512    |
  +-----+-----+   DX location B   +-------+   +------+------+
  | Router 2  |===================|Tr.VIF2|---^      |
  | AS 65010  |   10 Gbps         +-------+          | allowed prefixes
  +-----+-----+                                      v
        |                                     +-------------+
        |   Site-to-Site VPN (2 tunnels)      |  Transit    |
        +- - - - - - internet - - - - - - - ->|  Gateway    |
                                              |  AS 64513   |
                                              +--+---+---+--+
                                                 |   |   |
                                               prod dev shared VPCs

  AWS -> on-prem, same prefix:   DX preferred, VPN is standby
  on-prem -> AWS:                YOU decide, with local preference
```

---

## 💡 Real-World Use Cases

- **Starting a migration before the circuit lands:** The discovery and pathfinder waves run over VPN. The bulk replication waves wait for DX, so a slow carrier does not delay the whole programme.
- **Continuous replication without hurting the business:** MGN traffic over a shared internet line competes with office users. A dedicated VIF or a replication throttle keeps finance from noticing your project.
- **Encrypted private connectivity:** A regulator asks for encryption in transit even on private circuits. MACsec on the DX port, or a private IP VPN over a transit VIF, satisfies that without going back to the internet.

---

## 🔧 AWS CLI & Console Examples

### Check the physical layer first

```bash
aws directconnect describe-connections \
  --query 'connections[].{Id:connectionId,Name:connectionName,State:connectionState,Bw:bandwidth,Device:awsDeviceV2,MacSec:macSecCapable}' \
  --output table --region ap-south-1
# Two "redundant" circuits with the same Device value share one AWS router.
```

### Then the BGP sessions

```bash
aws directconnect describe-virtual-interfaces \
  --query 'virtualInterfaces[].{Vif:virtualInterfaceId,Type:virtualInterfaceType,State:virtualInterfaceState,Bgp:bgpPeers[].bgpStatus,Mtu:mtu}'
```

### Create the Direct Connect gateway and attach a Transit Gateway

```bash
aws directconnect create-direct-connect-gateway \
  --direct-connect-gateway-name corp-dxgw \
  --amazon-side-asn 64512

aws directconnect create-direct-connect-gateway-association \
  --direct-connect-gateway-id 11111111-2222-3333-4444-555555555555 \
  --gateway-id tgw-0abc1234 \
  --add-allowed-prefixes-to-direct-connect-gateway cidr=10.20.0.0/16 cidr=10.21.0.0/16

# With a Transit Gateway, the allowed prefixes are exactly what AWS
# advertises to you. Forget a VPC here and on-premises never learns it.
# The DX gateway and the Transit Gateway must use different ASNs.
```

### Build the backup VPN

```bash
aws ec2 create-customer-gateway \
  --type ipsec.1 --ip-address 203.0.113.10 --bgp-asn 65010

aws ec2 create-vpn-connection \
  --type ipsec.1 \
  --customer-gateway-id cgw-0abc1234 \
  --transit-gateway-id tgw-0abc1234 \
  --options '{"StaticRoutesOnly":false,"TunnelOptions":[{"IKEVersions":[{"Value":"ikev2"}],"StartupAction":"start","DPDTimeoutAction":"restart"},{"IKEVersions":[{"Value":"ikev2"}],"StartupAction":"start","DPDTimeoutAction":"restart"}]}'

# StartupAction=start makes AWS initiate the tunnel.
# The default waits for your side, so an idle tunnel can stay down.
```

### Are both tunnels really up?

```bash
aws ec2 describe-vpn-connections \
  --query 'VpnConnections[].{Id:VpnConnectionId,Tunnels:VgwTelemetry[].{Ip:OutsideIpAddress,Status:Status,Routes:AcceptedRouteCount}}'
# Routes: 0 on an UP tunnel means IPsec works and BGP does not.
```

### See which path the Transit Gateway chose

```bash
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id tgw-rtb-0abc1234 \
  --filters Name=type,Values=propagated \
  --query 'Routes[].{Cidr:DestinationCidrBlock,Via:TransitGatewayAttachments[].ResourceType}'
```

### Rehearse the failure

```bash
aws directconnect start-bgp-failover-test \
  --virtual-interface-id dxvif-0abc1234 \
  --test-duration-in-minutes 10

# AWS takes the BGP session down, then restores it after 10 minutes.
# Stop early with: aws directconnect stop-bgp-failover-test \
#   --virtual-interface-id dxvif-0abc1234
```

### Terraform: alarm when DX or a tunnel goes down

```hcl
resource "aws_cloudwatch_metric_alarm" "dx_down" {
  alarm_name          = "dx-connection-down"
  namespace           = "AWS/DX"
  metric_name         = "ConnectionState"
  dimensions          = { ConnectionId = var.dx_connection_id }
  statistic           = "Minimum"
  period              = 60
  evaluation_periods  = 2
  comparison_operator = "LessThanThreshold"
  threshold           = 1
  treat_missing_data  = "breaching"
  alarm_actions       = [var.network_oncall_topic]
}

resource "aws_cloudwatch_metric_alarm" "vpn_tunnel" {
  for_each            = toset(var.vpn_tunnel_ips)
  alarm_name          = "vpn-tunnel-down-${each.value}"
  namespace           = "AWS/VPN"
  metric_name         = "TunnelState"
  dimensions          = { TunnelIpAddress = each.value }
  statistic           = "Maximum"
  period              = 300
  evaluation_periods  = 2
  comparison_operator = "LessThanThreshold"
  threshold           = 1
  alarm_actions       = [var.network_oncall_topic]
}
```

---

## 🔐 Security Best Practices

- **Direct Connect is private, not encrypted:** Use MACsec on supported dedicated ports, a VPN over DX, or TLS end to end. Write down which one you chose, because an auditor will ask.
- **Insist on IKEv2 and modern algorithms:** A tunnel accepts a broad list of options by default so that old devices can connect. Restrict the list in `TunnelOptions` to what your firewall actually supports.
- **Keep pre-shared keys out of tickets:** The downloadable VPN configuration file contains them in plain text. Use certificate-based authentication or store the keys in Secrets Manager.
- **Filter BGP in both directions:** Accept only the prefixes you expect and advertise only what you own. One accidental `0.0.0.0/0` from a branch router can pull every VPC's internet traffic on-premises.

---

## 😄 Funny Things to Try

> *These are real commands that do unexpected/surprising/amusing things — always safe, always educational.*

```bash
# Find out which buildings your "cloud" physically walks into
aws directconnect describe-locations \
  --query 'locations[?region==`ap-south-1`].[locationCode,locationName]' \
  --output table
# Real street-level data centres. The cloud has a reception desk.

# Count the tunnels that are paid for and doing nothing
aws ec2 describe-vpn-connections \
  --query 'VpnConnections[?State==`available`].VgwTelemetry[] | [?Status==`DOWN`] | length(@)'
# Any number above zero is redundancy in name only.

# See where the path MTU really ends (Linux, from an EC2 instance)
tracepath -n 10.50.0.10
```

---

## ⚠️ Gotchas & Tricky Bits

- **Exceed 100 routes and the session goes down:** On a private or transit VIF, AWS accepts up to 100 advertised prefixes per BGP session for IPv4. The 101st does not just get ignored; it takes BGP down. Summarise before you advertise.
- **MTU differs by path:** A private VIF supports 9001 and a transit VIF supports 8500, while a VPN carries well under 1500 bytes of payload. Failing over from DX to VPN can hang large transfers while ping still works. Clamp the TCP MSS on your router.
- **A standard VPN tunnel tops out at 1.25 Gbps:** To go beyond that, use several tunnels with ECMP, which needs a Transit Gateway and BGP. A single large flow still rides one tunnel. A VPN behind a 10 Gbps DX circuit keeps you alive, not at full speed.
- **Two circuits in one building are one circuit:** For real resilience, use two DX locations and devices that are separate at each of them.
- **Longest prefix beats preference:** If the VPN advertises `10.50.1.0/24` and DX advertises `10.50.0.0/16`, the VPN wins for that /24 no matter what you intended. Advertise identical prefixes on both paths.
- **Port hours start without you:** DX billing begins when the connection becomes available or 90 days after you order it, whichever comes first. Do not order the port before the carrier has a date.
- **Pro Tip:** Schedule the BGP failover test *before* cutover and leave the MGN replication lag graph open while it runs. It is the cheapest rehearsal you will ever do, and it always finds something.

---

## 📸 Console Walkthrough

> *Step-by-step console path with what to look for at each step.*

1. **Navigate to:** `AWS Console → Direct Connect → Virtual interfaces → your VIF`
2. **Look for:** `State: available` and, under peerings, `BGP status: up`. You need both.
3. **Key field:** `Jumbo MTU` — enable it only when the whole path supports it, and expect a brief interruption on the connection when you change it.
4. **Then open:** `Direct Connect gateways → corp-dxgw → Gateway associations` and read the `Allowed prefixes`.
5. **Common mistake here:** Adding a new VPC to the Transit Gateway and forgetting this list, then debugging security groups for an hour.
6. **Confirm with CLI:**
   ```bash
   aws directconnect describe-direct-connect-gateway-associations \
     --direct-connect-gateway-id 11111111-2222-3333-4444-555555555555 \
     --query 'directConnectGatewayAssociations[].allowedPrefixesToDirectConnectGateway[].cidr'
   ```

---

## 🔗 Related Services

| Service | Why it connects |
|---------|-----------------|
| AWS Transit Gateway | The hub where DX and VPN paths meet and the preferred one is chosen |
| Route 53 Resolver | Carries DNS across the same link, and is often the first thing to fail |
| AWS Application Migration Service | Its replication traffic is usually the biggest user of a new circuit |
| Amazon CloudWatch | `ConnectionState` and `TunnelState` are the two alarms you need on day one |

---

*Part of the [AWS Mastery](https://github.com/naveenramasamy11/aws-mastery) series.*
