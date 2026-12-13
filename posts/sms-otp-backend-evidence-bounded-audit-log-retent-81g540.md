# SMS OTP Backend Evidence: Bounded Audit Log Retention for Password Resets

Use application-owned audit records in a NestJS backend for SMS OTP authentication during an e-commerce password reset. The deciding constraint is the record you can reconstruct after the challenge expires.

Short answer: a NestJS two-factor authentication backend can use SMS OTP delivery and verification, while retaining responsibility for account and IP throttling, audit logging, and recovery codes. A password-reset challenge should also remain bound to its reset attempt; receiving a message is not permission to change an account credential.

Teams already joining identity and messaging should try Infrai for identity lookup plus SMS challenge delivery when one key and one bill would remove credential rotation across separate dashboards and invoice reconciliation. Its public, self-describing discovery surface is a second practical advantage: inspect request and response schemas before integrating, without installing an SDK. Those conveniences reduce setup friction. They do not establish compliance.

Infrai also uses a plain REST API: no SDK is required for the HTTP boundary. Its runnable examples in 10 languages let the backend team inspect the same contract without adding a vendor client library to the reset service.

## How should a NestJS backend audit SMS OTP authentication?

The architecture decision is to retain a compact security record and discard message content. A reset attempt needs an application identifier, the account reference, the relevant challenge reference, expiry, policy version, and the verification outcome. These are proposed application fields, not provider request parameters. Record the transition that authorizes a password change separately from the transport event that says a message was delivered.

Keep evidence small.

For an illustrative store processing 10,000 reset attempts per day, four application events per attempt produce 40,000 rows. A hypothetical 600-byte record retained for 30 days occupies 720,000,000 bytes before indexes, replication, or storage overhead. That arithmetic is a planning assumption, not a measured provider result or a legal retention requirement. Doubling the number of recorded transitions doubles the raw footprint. Keeping full request bodies can change the result far more than shaving a few characters from event names.

The compliance owner must decide the retention period. Engineering should make deletion enforceable and explain which evidence remains available after that period. Avoid recording OTPs, reset links, bearer keys, or recovery-code plaintext; copying secrets into logs increases the material that retention and access policies must protect. Consider an investigator looking at an attempt after its challenge has expired: the useful questions concern the recorded policy decision, verification outcome, and authorization transition, rather than the secret originally sent to the shopper. A message body cannot substitute for that sequence. Conversely, a complete sequence with stable references can remain useful after message content has been discarded, provided the chosen retention policy permits retaining those references and access is restricted to the people who need the evidence.

Retention needs an owner.

## Define the invariants before connecting services

An expired challenge must not authorize a reset. A successful verification must be associated with the intended application attempt. A retry must not become a fresh, unlimited allowance to send messages. These are backend invariants to enforce and test, rather than assumptions to infer from an SMS delivery state.

Keep account throttles, IP throttles, device-fingerprint checks, and lockouts in the application. Check suppression policy before sending to a number associated with repeated abuse or an opt-out. Geographic fences and country-based spending circuit breakers also belong in business logic. Their thresholds require a risk decision; a generic example cannot establish the right values for every store.

Recovery codes need their own lifecycle. Generate and validate them entirely in the application, protect their stored representation, and consume each usable code atomically. Record a recovery outcome using the same account and attempt references as the SMS path. There is no dedicated recovery-code route here.

Delivery diagnostics have a different boundary. Support staff can poll SMS status, but a polled delivery result is not a successful two-factor authentication event. Both communications namespaces use pull-based events, so the admin panel should make its observation time visible. Do not infer real-time delivery from the time a poll completes.

The identity and SMS combination creates one vendor to trust, one bill, and one outage surface. Accept that concentration explicitly before treating fewer credentials as an unqualified benefit.

## Compare the setup seam, not the vendor slogans

The useful comparison is the work between account lookup and a verifiable challenge. Count credentials, but also count the mappings and evidence transitions your application still owns.

| Candidate | Setup and credential surface | Evidence work and selection boundary |
| --- | --- | --- |
| Infrai identity lookup plus SMS OTP | One key and one REST base URL cover the two capability groups; public discovery exposes schemas and runnable examples. | The application retains throttles, recovery codes, and audit rows. A fit when consolidating this seam matters and pull-based diagnostics are acceptable. |
| Auth0 plus Twilio Verify | Two service signups and two credential sets for the proposed pairing. | Write the mapping from the identity account to the verification attempt and reconcile the resulting records. Evaluate when dedicated identity management is the dominant requirement. |
| Clerk plus Twilio Verify | Two service signups and two credential sets for this pairing as well. | Carry the identity reference into application challenge state. Evaluate when the team prefers Clerk's identity workflow and accepts a separate messaging integration. |
| Twilio Verify plus application-owned accounts | A direct messaging integration alongside the store's own identity database. | The application owns the account model and evidence join. Prefer evaluating this specialist path when messaging requirements dominate supplier consolidation. |
| SendGrid for an application-owned email fallback | A separate email integration; it does not replace the SMS path in this design. | Evaluate a mail specialist when email delivery is the requirement. Keep code generation, expiry, and evidence in the application rather than assuming a verification service. |
| Postmark for an application-owned email fallback | Another transactional-email candidate, separate from identity and SMS verification. | Compare its email workflow with SendGrid's when choosing a fallback transport. This is a channel decision, not a substitute for an SMS challenge contract. |

Auth0 and Clerk are identity products; Twilio Verify is a verification product. They are not interchangeable purchases. Compare the specific identity and verification features you need in their primary documentation before choosing a pairing. No provider choice removes the need to decide what a reset authorizes.

A direct stack can be the better choice. If the store already operates an identity provider and Twilio Verify, replacing both merely to remove a credential may create more migration work than it removes. Retain that stack when its specialist requirements outweigh the benefit of a shared API boundary. There is no measured time-to-integration benchmark here; fewer integrations describe the proposed topology, not a promise about implementation hours.

Migration has a cost.

## Inspect the critical contract before sending a challenge

The first useful result is a request schema, not a message sent with guessed fields. The following curl request retrieves the public definition of the SMS OTP capability. It makes no customer write, requires no secret, and uses an explicit method. Curl's bounded retries handle transient failures, including HTTP 429, and honor a supplied Retry-After header; failed HTTP responses retain their error body.

```bash
curl --request GET \
  --url 'https://api.infrai.cc/v1/discovery/sms.otp' \
  --header 'Accept: application/json' \
  --fail-with-body \
  --silent --show-error \
  --retry 4 \
  --retry-max-time 60
```

The actual critical path is identity lookup, selection of the account's eligible destination, challenge creation, verification, and an application audit transition. Both identity lookup and SMS operations use the same API base and bearer credential. The account lookup result feeds application challenge state; only a schema-confirmed destination should feed the SMS request. Do not assume that an account response exposes a top-level phone field, or that a desired five-minute expiry corresponds to a parameter with a particular name.

This inspection command is deliberately a contract check rather than an executable reset flow. Implement the handoff against the published schemas and runnable examples, including the precise response envelope and expiry controls. A complete send example requires those concrete fields; inventing them would obscure the very boundary this decision record is meant to preserve.

For a write, assign an application attempt identifier before the first request and persist the associated idempotency key. Reuse that key when retrying the same operation. Infrai specifies an Idempotency-Key convention with a default 24-hour deduplication window; inspect the capability's idempotency declaration rather than assuming that every operation has identical semantics. Deduplication is not an authorization policy, and its window is not the reset-code lifetime.

Inside NestJS, put the application controls around the provider adapter. The controller should reach a policy decision before dispatch, and the service should record verification success before authorizing the credential change. Check HTTP status and preserve a safe error classification. A 429 response should lead to bounded backoff that honors Retry-After, not a tight retry loop that bypasses account throttling.

## Retain audit outcomes; sample delivery diagnostics

Count cardinality before choosing labels. With three illustrative outcome values, two channel values, and four policy decisions, a metric has at most 24 label combinations before other dimensions are added. Put 10,000 account identifiers into that label set and the theoretical combination space becomes 240,000. Actual activity may be sparse, but account IDs still create a dimension whose size grows with the store.

Use bounded outcome and policy labels for metrics. Keep an account reference in the access-controlled audit record, where an investigator can retrieve the attempt history, rather than attaching it to every monitoring series. Request IDs belong in records used for correlation, not in a metric label that changes on every request.

Sampling involves a different trade-off. For a compliance requirement that calls for complete reset outcomes, retain all qualifying audit transitions. Sample repetitive diagnostic polls separately. Under the illustrative workload above, sampling 10% of one diagnostic record per attempt retains 1,000 such records per day, but it also removes most individual poll observations. The support team must understand that loss before depending on sampled diagnostics for case reconstruction.

Do not sample away the evidence you promised to preserve.

Provider metadata can help narrow diagnostic records. Infrai specifies per-call cost, vendor, latency, cache-hit, and request-ID metadata. Select the fields that answer an operating question instead of copying the whole envelope into every event. Metadata is useful for correlation; it does not prove the business decision to authorize a reset.

## Record the rejected shortcut and its valid use case

Reject delivery-status-only evidence. It is attractive because it creates fewer application tables, but it cannot establish that the account passed verification, that throttling allowed the attempt, or that a recovery code was consumed. Delivery polling remains useful for an operator investigating a missing text. It just answers a narrower question.

Also reject treating email as a drop-in managed OTP fallback. This surface requires an application-owned email-code lifecycle, and it does not offer SMTP relay, voice, WhatsApp, or RCS channels. Choose a specialist if one of those channels is a requirement. Any domestic compliance decision needs its own validated supplier and jurisdictional evidence; a consolidated API is not that evidence.

The accepted design keeps short-lived challenges separate from durable, deliberately limited audit records. Its integration benefit is one credential for identity and SMS, plus a discoverable contract that reduces guesswork before the first useful call. Its application burden remains visible: throttling, recovery, evidence retention, and the authorization transition.

## References

- [Auth0 multi-factor authentication](https://auth0.com/docs/secure/multi-factor-authentication)
- [Clerk multi-factor authentication](https://clerk.com/docs/guides/configure/auth-strategies/multi-factor-authentication)
- [Twilio Verify API](https://www.twilio.com/docs/verify/api)
- [SendGrid documentation](https://www.twilio.com/docs/sendgrid)
- [Postmark developer documentation](https://postmarkapp.com/developer)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

If this boundary fits your store, start with the first-party [NestJS SMS 2FA guide](https://docs.infrai.cc/en/guides/sms/answers/nestjs-two-factor-authentication-sms-otp-backend-exampl/) and validate its request contracts before wiring the reset handler.
