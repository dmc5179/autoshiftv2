# model-egress

Denies the cloud metadata endpoint to the namespaces that run models and agents.

Everything else in the RHOAI stack controls **ingress** — who may call a model
(`MaaSAuthPolicy`), and how fast (`MaaSSubscription`, Kuadrant rate limits). This
is the other direction: what the model itself may reach.

Off by default.

## Why this rule first

A model that can reach `169.254.169.254` can read the node's instance
credentials. On AWS that is a direct path from prompt injection to the cloud
account — the model is talked into fetching a URL, and the attacker has a
credential.

It is also the cheapest rule to turn on. No legitimate workload in a model
namespace has any reason to call the metadata service, so denying one link-local
address breaks nothing. That combination — high value, near-zero blast radius —
is why it ships alone rather than as part of a broader egress posture.

## Configuration

```yaml
config:
  model-egress:
    baseline:
      priority: 50
    namespaces:
      - 'llm'
```

Enable with `autoshift.io/model-egress: 'true'`. The label is the only switch.

| Key | Default | Notes |
|---|---|---|
| `namespaces` | | required. The `AdminNetworkPolicy` selects these namespaces by name. A namespace that does not exist yet is fenced as soon as it is created; the policy does not create it |
| `baseline.priority` | `50` | `AdminNetworkPolicy` priority; a lower value wins between policies |

The `llm` namespace in the sample is an example; list the namespaces your models and agents run in.
The list is the boundary: a model deployed into a namespace that is not on it is not fenced.

The policy fails, and says so, when `namespaces` is missing or empty, because an
`AdminNetworkPolicy` that selects no namespace protects nothing while reporting Compliant. It also
fails when the cluster's rendered-config ConfigMap is missing.

**Do not list `models-as-a-service` or `redhat-ai-gateway-infra`.** maas-api,
Limitador and Authorino all make outbound calls, and breaking them surfaces as a
403 or 504 at the gateway rather than as anything network-shaped.

## What it creates

| | |
|---|---|
| `policy-model-egress-baseline` | One cluster-scoped `AdminNetworkPolicy` denying `169.254.169.254/32` and `fd00:ec2::254/128`, plus an explicit cluster-DNS allow |

DNS is allowed even though an `AdminNetworkPolicy` with only a `Deny` rule leaves
other traffic to the cluster default. It is there so that adding a default-deny
layer later cannot silently break name resolution — a failure that presents as a
broken model, not as a network problem.

`v1alpha1` is the only version OpenShift 4.22 serves for this kind.

## Not covered yet

Deliberately out of scope here. Each is worthwhile, and each can take a working
cluster down if a rule is wrong, so they are tracked and staged separately rather
than bundled in:

- **Default-deny egress with an allowlist** (`NetworkPolicy`). The real lockdown,
  and the real risk.
- **FQDN allowlisting** (`EgressFirewall`). The reason a CIDR is not enough: an
  `ipBlock` for a CDN range permits every tenant of that CDN, including one an
  attacker rented this morning. Only `EgressFirewall` matches a hostname. Note it
  governs only traffic leaving the cluster, so it does not replace
  `NetworkPolicy` — they cover different halves.
- **ACL audit logging** (`k8s.ovn.org/acl-logging`), so a blocked attempt is a log
  line rather than a silence.
- **A readiness assertion** that OVN actually programmed the rules. An
  `EgressFirewall` object can exist unenforced, and the policy that created it
  still reports Compliant.

Two things that will matter when that work lands, learned while prototyping it:

- A terminal `Deny 0.0.0.0/0` is **mandatory**. With no `EgressFirewall` present
  the default is Allow and rules evaluate in order, so an allowlist without one
  permits everything while looking restrictive.
- One `EgressFirewall` per namespace, named `default` — the CRD pins
  `metadata.name` to `^default$`, and each rule's `to` has `maxProperties: 1`.

## What this cannot close

**Pods on the host network.** OVN applies the rule to a pod's own network interface. A pod
with `hostNetwork: true`, or one privileged enough to enter the node's network namespace,
sends traffic that never passes through it. Keep model namespaces on the `restricted-v2`
security context constraint.

**A forwarder in another namespace.** Only the listed namespaces are fenced, and nothing here
stops them reaching other pods. A pod in an unlisted namespace that fetches URLs on request
can fetch the metadata endpoint for them.

**DNS exfiltration.** Data encoded in subdomain labels still reaches CoreDNS,
which forwards it upstream. That resolution leaves via the node, so no pod-level
egress rule sees it. Closing it needs CoreDNS forward-policy work.

**Content, as opposed to connections.** NeMo Guardrails filters the inference
request path; it cannot see an outbound call an agent process makes. It lowers
the chance that something asks to make an outbound call. Network policy is what
stops the call.
