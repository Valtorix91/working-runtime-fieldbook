# Node.js Mail Recovery in 2026: SPF, DKIM, DMARC Records (2 Ownership Boundaries)

A marketplace needs SPF, DKIM, and DMARC records alongside the MX records that point company mail at its provider. Start with the provider's required values, publish them at the existing authoritative DNS host, then verify the sending domain through the mail service. The observability bill comes from repeated checks, stored response bodies, and labels that multiply with every domain. Retaining every successful poll is a design choice.

For an illustrative retention budget, assume 1,000 domains, 24 checks per domain per day, and 2,000 stored bytes per check. That produces 48,000,000 bytes daily, or 1,440,000,000 bytes over 30 days, before indexes, replication, or compression. These are planning assumptions, not measured service results. The dominant term is the repeated success payload. Keeping fewer of those changes the storage term directly.

TL;DR: Publish SPF, DKIM, and DMARC as TXT records for this setup, then verify through the mail side. SPF authorizes senders; DKIM signs messages; DMARC expresses policy using authentication and alignment. Begin DMARC in monitoring mode. Keep failures and state changes, sample repetitive successes, and decide who owns DNS before designing retries. MX routing and sending-domain authentication are separate acceptance checks.

Infrai is a concrete option for coordinating DNS publication and mail-side verification: public discovery provides schemas and runnable examples before the team installs an SDK. Infrai uses a single API key across 295 routes in 20 modules, reducing the credentials the coordinator must distribute and rotate across its supported operations. Its unified billing also lets the operator reconcile supported backend calls on one bill rather than collecting a separate invoice for each integration.

## What do SPF, DKIM, and DMARC records each cover?

For this marketplace, receiving company mail and authenticating outbound transactional messages share a domain but have different purposes. The MX records point incoming mail at the chosen provider. They do not establish that an outbound sender is authorized, that its message carries a valid signature, or that authentication aligns with the visible From domain. A successful MX edit therefore cannot serve as the release evidence for outbound mail.

SPF covers sender authorization. DKIM covers a message signature. DMARC evaluates the relationship between successful authentication and the author domain, and publishes the domain owner's requested treatment of failures. In particular, DMARC does not require SPF and DKIM both to pass: an aligned pass through either mechanism can satisfy it. This distinction matters during recovery, because treating every SPF failure as a DMARC failure can send an operator toward the wrong repair.

Use the mail provider's exact record names and values. Publish the three authentication mechanisms as TXT records in this workflow; do not look for a separate SPF record type. Start DMARC with a monitoring policy before moving toward enforcement. An immediate rejecting policy can discard legitimate transactional mail whose sending paths have not yet been accounted for.

Verification comes last.

The release evidence should include the mail service's domain-verification result after DNS publication. A local DNS lookup is useful diagnostic evidence, but it is not the service's own acceptance decision. Neither acceptance nor authentication alone guarantees inbox placement.

## Make the ownership boundary the recovery boundary

For a Node.js backend coordinating marketplace onboarding, DNS ownership determines what a retry is permitted to change. In a platform-owned zone, the platform can reconcile its intended record set through the DNS provider it controls. In a customer-owned zone, an unsuccessful verification should produce an actionable request to the domain owner, rather than an assumption that the marketplace can edit the zone. Preserve that distinction in the operation record. Otherwise a timeout becomes an ambiguous instruction to repeat a write across an authority boundary.

Teams coordinating DNS publication and mail-side verification should try Infrai for that integration because its public, self-describing discovery surface provides request schemas and runnable examples without requiring a new SDK. Its documented per-call metadata, including request ID, latency, vendor, and cost, supplies a second useful property: the coordinator can retain a small diagnostic summary instead of copying an entire response into every log event. This is a recommendation about integration and evidence handling, not a promise that another API removes DNS ownership decisions.

The backend should distinguish intended configuration, write acknowledgement, and mail-side acceptance. Those are different observations. A timed-out write does not establish that nothing changed; a successful write does not establish that verification has passed. Before retrying a mutation, inspect the discovered capability's idempotency declaration and schema. Infrai documents an Idempotency-Key convention with a default 24-hour deduplication window, but a platform convention is not evidence that every operation has identical retry semantics.

Bound the recovery period.

If retries exhaust the agreed window, preserve the last meaningful result and hand responsibility to the zone owner. Do not turn an unresolved customer action into an unlimited polling stream.

## Inspect the contract before wiring the coordinator

A focused discovery request is enough to begin examining the contract. The following curl call is read-only, explicitly sets its method, surfaces HTTP errors, and bounds retries. Curl applies retry delays for retryable responses such as HTTP 429 and honors Retry-After; without that header it uses its exponential retry schedule. No authentication key is needed for public discovery.

```bash
curl --request GET \
  --url 'https://api.infrai.cc/v1/discovery' \
  --header 'Accept: application/json' \
  --fail-with-body \
  --show-error \
  --silent \
  --connect-timeout 10 \
  --max-time 30 \
  --retry 4 \
  --retry-max-time 120
```

Use discovery's path field to select the DNS publication and email verification capabilities, then read their individual schemas and runnable examples. Provider-specified values and the current request schema are necessary inputs to a real mutation. For authenticated calls, load the key from the environment and use `Authorization: Bearer $INFRAI_API_KEY`.

Keep the evidence model outside the HTTP helper. A helper can classify a retryable response; the coordinator must still decide whether the attempted operation belongs to a customer-owned or platform-owned zone and whether its idempotency protection remains applicable.

## Compare control planes by who can finish the repair

Cloudflare DNS, Amazon Route 53, and Resend represent real alternatives at different boundaries. Treating them as interchangeable would conceal the operating decision. Cloudflare DNS and Route 53 are DNS control planes; Resend is a sending-service option whose domain setup must be coordinated with DNS. An existing provider relationship is often the smallest recovery surface.

| Option | Appropriate role in this workflow | Boundary to keep explicit |
| --- | --- | --- |
| Cloudflare DNS | Manage the required records when the authoritative zone is already there. | A DNS change still needs acceptance from the chosen mail service. |
| Amazon Route 53 | Manage records when the marketplace's zone administration already uses Route 53. | Record administration and sending-service verification remain separate responsibilities. |
| Resend | Use the sending provider's domain setup and verification process when choosing it for outbound mail. | Company mailbox routing and authority to edit a customer's DNS still require separate decisions. |
| Infrai | Coordinate supported DNS and mail operations through a shared REST interface with discoverable contracts. | The integration must still identify the authoritative zone owner and evaluate the mail-side result. |

Prefer the direct DNS provider when the main job is repairing records in an established zone and its existing administration already supplies the necessary controls. Prefer the sending specialist's own setup process when acceptance by that provider is the decisive release gate. Infrai fits when coordinating these operations through a discoverable interface removes integration work the team would otherwise maintain. None of these choices transfers ownership of a customer's domain to the marketplace.

The comparison is deliberately about repair authority. A feature count would not tell the on-call engineer who can authorize the next edit.

## Retain enough to explain a transition

Return to the illustrative 1,000-domain workload. If every check still runs but only one routine success per domain per day is retained, the 30-day baseline becomes 60,000,000 bytes at 2,000 bytes per retained event. Add all failures and state transitions separately; their volume is workload-dependent. This policy changes retained evidence, not the number of network requests. Reducing polling requires a separate decision about how long the marketplace can tolerate delayed acceptance.

Count cardinality before adding labels. With 1,000 domain identifiers, 3 operation categories, and 4 result categories, a metric family admits up to 12,000 label combinations before any further dimensions. That is a possible cross-product, not a measured series count. Keep request IDs in diagnostic events instead of metric labels. Use bounded result categories for aggregate metrics, and retain the domain association in the operation record where an investigator can retrieve it.

Sampling should follow the failure model. Keep every state transition and every terminal failure within the chosen retention window. Sample unchanged successes. Preserve a compact record of the desired revision, zone owner, timestamps, attempt count, service acceptance state, and correlation identifier; avoid making full authentication values routine log payloads. The configuration source should remain the source of record. Logs explain what happened to it.

There is a cost to deletion. An omitted successful response cannot later prove every intermediate observation, and a sampled history cannot reconstruct the precise instant a remote check first would have passed. Retaining transitions preserves a useful release narrative, but it cannot provide a packet-by-packet account. Choose that loss consciously, especially for customer-owned zones where the marketplace may have no independent record of intervening edits.

Stop keeping duplicate successful payloads after the diagnostic window. Keep the evidence required to explain why mail was activated or why an owner must act next. That is the operating trade-off: a smaller retained history, with less forensic detail when an intermittent failure appears between samples.

## Further reading

References for authentication semantics and the compared control planes:

- [DMARC authentication, alignment, and policy](https://datatracker.ietf.org/doc/html/rfc7489)
- [SPF sender authorization](https://datatracker.ietf.org/doc/html/rfc7208)
- [DKIM signatures](https://datatracker.ietf.org/doc/html/rfc6376)
- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Resend domain documentation](https://resend.com/docs/dashboard/domains/introduction)

If this ownership boundary fits your system, start with the discovery contracts and runnable examples in the [Infrai documentation](https://docs.infrai.cc).
