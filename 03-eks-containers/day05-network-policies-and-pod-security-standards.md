# ☁️ Network Policies & Pod Security Standards — AWS Mastery

> **A fresh EKS cluster is an open-plan office: every pod can walk up to every other pod and start talking.**

---

## 📖 Concept

Teams moving from VMs to EKS usually bring their security groups and leave their segmentation behind. On EC2 the web tier could not reach the payments database unless somebody wrote a rule. On Kubernetes the default is the reverse: any pod can open a connection to any other pod in any namespace. One compromised container in a forgotten test namespace then has a network path to everything. NetworkPolicy closes that gap.

A NetworkPolicy object does nothing by itself. Something has to enforce it, and for years on EKS that meant installing Calico. The Amazon VPC CNI can now do it natively: a controller in the managed control plane turns your policies into `PolicyEndpoint` resources, and a node agent on each worker enforces them with eBPF. **It is off by default.** You can apply a perfect set of policies to a cluster, see them in `kubectl get netpol`, and have none of them enforced.

Newer versions of the VPC CNI add `ClusterNetworkPolicy`, which addresses the other half of the problem. Namespace policies belong to app teams, and app teams can delete them. Cluster policies belong to the platform team and come in two tiers. **Admin** rules are evaluated first and namespaces cannot override them. **Baseline** rules are evaluated last, as defaults that namespaces can override. "Nobody talks to the metadata service" is an Admin rule. "Namespaces are isolated unless they say otherwise" is a Baseline rule.

Network rules limit what a pod can *reach*. **Pod Security Standards** limit what a pod can *be*. The built-in Pod Security Admission controller checks each pod against one of three profiles, `privileged`, `baseline` or `restricted`, according to labels on the namespace. The two work best together, because a pod running with `hostNetwork: true` sidesteps network policy completely, and the `baseline` profile is what stops people creating one.

---

## 🏗️ Architecture Snapshot

```
  kubectl apply
       |
       v
  +-----------------------------------------------+
  |  EKS control plane                            |
  |   1. Pod Security Admission (namespace label) |--> reject bad pods
  |   2. Network policy controller                |--> PolicyEndpoint CRs
  +----------------------+------------------------+
                         |
                         v
  +-----------------------------------------------+
  |  Worker node (EC2, Linux)                     |
  |   aws-node pod                                |
  |     - aws-node (VPC CNI)                      |
  |     - aws-eks-nodeagent (loads eBPF rules)    |
  |                                               |
  |   [web] ---ok---> [orders-api] --ok--> [db]   |
  |   [web] -------------- X ------------> [db]   |
  +-----------------------------------------------+

  Order of evaluation for one connection:

  Admin tier        Deny / Accept stop here, Pass moves on
      |
  NetworkPolicy     the namespace owner's own rules
      |
  Baseline tier     platform defaults, can be overridden
      |
  Default           deny once a policy applies to the pod
```

---

## 💡 Real-World Use Cases

- **Rebuilding VM-era segmentation:** During a move from VMware to EKS, the old firewall rules between web, app and database tiers become three small policies per namespace, reviewed in Git with the workload.
- **Multi-tenant clusters:** Each team gets a namespace with a `restricted` security label and a default-deny policy stamped in at creation, so isolation does not depend on every team remembering it.
- **Protecting node credentials:** One Admin-tier rule blocks pods from the instance metadata endpoint across the whole cluster, so a pod cannot borrow the node role.

---

## 🔧 AWS CLI & Console Examples

### Check the CNI version, then switch enforcement on

```bash
aws eks describe-addon \
  --cluster-name prod --addon-name vpc-cni \
  --query addon.addonVersion --output text --region ap-south-1
# You need v1.21.0 or later for standard plus admin policies

aws eks update-addon \
  --cluster-name prod --addon-name vpc-cni \
  --resolve-conflicts PRESERVE \
  --configuration-values '{"enableNetworkPolicy":"true","nodeAgent":{"enablePolicyEventLogs":"true"}}'

kubectl -n kube-system rollout status ds/aws-node
```

`--configuration-values` replaces the whole configuration. If you already set something such as prefix delegation, include it in the same JSON.

### Start every namespace closed, but keep DNS

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: orders
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
  namespace: orders
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
```

### Allow exactly one path

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-to-orders-api
  namespace: orders
spec:
  podSelector:
    matchLabels: { app: orders-api }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app: web }
      ports:
        - { protocol: TCP, port: 8080 }
```

Because egress is also denied by default, the `web` pods need a matching egress rule towards `orders-api`. Both ends have to agree.

### Block the metadata service cluster-wide

```yaml
apiVersion: networking.k8s.aws/v1alpha1
kind: ClusterNetworkPolicy
metadata:
  name: deny-imds
spec:
  tier: Admin
  priority: 10
  subject:
    namespaces: {}
  egress:
    - name: deny-metadata
      action: Deny
      to:
        - networks:
            - 169.254.169.254/32
```

This API is `v1alpha1`. Run `kubectl explain clusternetworkpolicy.spec.egress --recursive` against your own cluster before you template it, because fields can still change. Roll out IRSA or EKS Pod Identity first, or anything still relying on the node role will break.

### Label namespaces with a Pod Security Standard

```bash
# Dry run first: which running pods would break the rule?
kubectl label --dry-run=server --overwrite ns orders \
  pod-security.kubernetes.io/enforce=restricted

# Then warn and audit, while enforcing the looser profile
kubectl label --overwrite ns orders \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted
```

### A pod spec that passes `restricted`

```yaml
securityContext:
  runAsNonRoot: true
  seccompProfile: { type: RuntimeDefault }
containers:
  - name: orders-api
    image: 111122223333.dkr.ecr.ap-south-1.amazonaws.com/orders-api:1.4.2
    securityContext:
      allowPrivilegeEscalation: false
      capabilities: { drop: ["ALL"] }
      readOnlyRootFilesystem: true   # not required, still worth it
```

### Test it like an attacker

```bash
kubectl -n orders run probe --rm -it --restart=Never \
  --image=public.ecr.aws/docker/library/busybox:1.36 -- \
  wget -qO- -T 3 http://orders-api:8080/healthz
# wget: download timed out   <- this is what success looks like
```

In a namespace that already enforces `restricted`, this pod is rejected before it starts. Run it from another namespace instead.

---

## 🔐 Security Best Practices

- **Default-deny first, exceptions second:** A namespace with only allow rules for one app leaves every other pod in it wide open. The empty `podSelector` covers pods that do not exist yet.
- **Enforce `baseline` everywhere and `restricted` where you can:** Leave `privileged` to namespaces such as `kube-system` that run node agents. Record each exception next to the label.
- **Set the IMDS hop limit to 1 as well:** `HttpPutResponseHopLimit=1` in the node launch template blocks most pods from IMDS even if somebody removes the network policy.
- **Ship the policy logs:** With event logs enabled, denied flows are written on each node to `/var/log/aws-routed-eni/network-policy-agent.log`. A sudden run of denies from one pod is an early sign of a compromise.

---

## 😄 Funny Things to Try

> *These are real commands that do unexpected/surprising/amusing things — always safe, always educational.*

```bash
# Ask Kubernetes which namespaces have no bouncer at the door
for ns in $(kubectl get ns -o jsonpath='{.items[*].metadata.name}'); do
  n=$(kubectl -n $ns get netpol --no-headers 2>/dev/null | wc -l)
  [ "$n" -eq 0 ] && echo "$ns: come on in, everyone"
done

# See your neat YAML after EKS has translated it into IP addresses
kubectl -n orders get policyendpoints -o yaml | head -40
# Look, but do not edit. The controller owns these.

# Find the pods that skipped the queue altogether
kubectl get pods -A -o json | \
  jq -r '.items[] | select(.spec.hostNetwork==true) | .metadata.namespace+"/"+.metadata.name'
# These share the node's network. Your pod policies do not apply to them.
```

---

## ⚠️ Gotchas & Tricky Bits

- **Policies without enforcement fail silently:** The API server accepts NetworkPolicy objects whether or not anything enforces them. Always prove a deny with a real connection test.
- **EC2 Linux nodes only:** The VPC CNI feature does not apply to Fargate pods or Windows nodes. For Fargate, use security groups for pods.
- **The indentation of one dash changes everything:** `namespaceSelector` and `podSelector` in the *same* list item mean AND. As two items they mean OR, which can open your pods to an entire namespace.
- **There is a gap when a pod starts:** In the default `standard` mode, a new pod can talk freely for a moment until its rules arrive. Setting `NETWORK_POLICY_ENFORCING_MODE=strict` closes the gap, but then every pod needs an explicit policy, CoreDNS included.
- **Service port and container port should match:** The VPC CNI documentation lists this as a requirement. `port: 80` with `targetPort: 8080` is a common reason for a rule that looks right and does not work.
- **Health checks from the load balancer are traffic too:** With ALB IP targets, requests arrive from the load balancer's subnets. Allow those CIDRs with an `ipBlock`, or every target goes unhealthy the moment you apply default-deny.
- **Pro Tip:** Moving from Calico? Remove its policies and *replace the nodes*. Leftover iptables rules on old nodes produce connection failures that match no policy you can find.

---

## 📸 Console Walkthrough

> *Step-by-step console path with what to look for at each step.*

1. **Navigate to:** `AWS Console → EKS → Clusters → prod → Add-ons → Amazon VPC CNI → Edit`
2. **Look for:** `Optional configuration settings`, which holds the JSON configuration and its schema.
3. **Key field:** `Configuration values` — add `"enableNetworkPolicy": "true"`. The value is a string, not a boolean.
4. **Common mistake here:** Leaving the conflict resolution on `Override` when someone has tuned `aws-node` by hand, which silently undoes their changes.
5. **Confirm with CLI:**
   ```bash
   kubectl -n kube-system get ds aws-node \
     -o jsonpath='{.spec.template.spec.containers[*].name}'
   # aws-node aws-eks-nodeagent

   kubectl -n kube-system get ds aws-node -o yaml | grep enable-network-policy
   # - --enable-network-policy=true
   ```

---

## 🔗 Related Services

| Service | Why it connects |
|---------|-----------------|
| Security groups for pods | Controls traffic between pods and AWS resources such as RDS |
| Amazon GuardDuty (EKS protection) | Detects suspicious behaviour that a policy did not stop |
| EKS Pod Identity / IRSA | Removes the need for pods to reach IMDS at all |
| Amazon CloudWatch Logs | A searchable home for denied-flow logs from every node |

---

*Part of the [AWS Mastery](https://github.com/naveenramasamy11/aws-mastery) series.*
