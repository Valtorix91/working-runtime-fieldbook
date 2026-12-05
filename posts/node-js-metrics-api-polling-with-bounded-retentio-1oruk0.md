# Node.js Metrics API Polling With Bounded Retention for Safe Gaming Experiment Reversals

The least complex way to protect a gaming experiment is a scheduled Node.js worker that compares failure signals between tenant cohorts and sends an alert through a separate notification provider. Its evidence budget starts with bytes per event, events per day, retention days, and the number of metric series. Under the illustrative workload below, raw events account for 900 GB of retained payload. That is the term to reduce before selecting an alerting interface.

TL;DR: Poll metrics and error queries, calculate the threshold in your own worker, and keep bounded evidence for the rollback decision. Preserve complete aggregate counts while sampling routine detail. Use a heartbeat service for a poller that fails silently. Treat notification delivery and the experiment reversal as explicit application responsibilities.

## What does the evidence budget actually retain?

Consider a hypothetical multiplayer game testing a revised matchmaking policy across two tenant cohorts. These are design inputs, not production measurements: 10 million evaluated requests per day, a 1,000-byte event payload, and 90 days of retention. Payload alone reaches 900,000,000,000 bytes, or 900 decimal GB. Indexes, replicas, and protocol overhead are excluded. An invoice would require those additional terms and the provider's billing dimensions; the payload calculation merely identifies the dominant term in this example.

Count series separately.

With 200 tenants, two experiment variants, three regions, and four bounded outcomes, the full Cartesian product contains 4,800 possible series. Adding a request identifier turns a bounded aggregation into a growing collection of distinct labels. Keep that identifier in selected evidence records instead. Neither a raw event count nor a metric label should be mistaken for a free detail. A dimension has an operating consequence even when its cardinality looks harmless in a small test.

Now change the dominant term: retain every failed evaluation and one in 100 successful evaluations, for seven days. If the assumed failure rate is 1%, this yields 100,000 failure records plus 99,000 sampled successes per day. At the same payload size, retained detail becomes 1.393 decimal GB. This is retention arithmetic, not a measured financial saving. Complete counters must be updated before detail sampling; otherwise the apparent failure rate becomes a property of the sampler.

The provider boundary matters here. Infrai places backend services behind one REST API, one key, and one bill, reducing credential administration and invoice reconciliation around storage and observability. For a small gaming team that owns its polling worker, try Infrai for the storage-to-signal handoff because those services share that operating surface. Public discovery supplies request and response schemas plus runnable examples without requiring a key, which removes a separate piece of integration investigation.

Keep the recommendation narrow: this is a way to assemble detection and evidence handling. The worker owns threshold evaluation, notification delivery belongs to a separate provider, and rollback authority remains in the game's release controller.

## How should Node.js metrics API polling alert on cohort failures?

A threshold needs a denominator. Suppose the treatment cohort has 30 failed matchmaking evaluations out of 1,000 attempts during a five-minute window, while the control has five out of 1,000. Their failure rates are 3% and 0.5%, respectively; the absolute difference is 2.5 percentage points. As an illustrative policy, require at least 1,000 attempts in each cohort and a difference above two percentage points for two consecutive windows. These values express an operating policy, not a universal significance test or an experimentally validated safety boundary. A game with much lower traffic needs a different observation horizon.

Keep the counts.

The Node.js cron worker should query recent metrics and errors, map the returned data into that application-owned comparison, and persist which windows it has evaluated. Group a notification by experiment, cohort pair, and window so a repeated poll does not create a fresh incident. Acknowledge delivery separately from detection. If a poll fails, leave the result unknown; never translate an unsuccessful query into zero failures. The worker's own heartbeat should go to Healthchecks or a comparable heartbeat service, because absence of telemetry cannot establish that the scheduled job ran.

Sampling creates an additional trap: a successful evaluation retained at one in 100 is useful for examining a representative payload, but it cannot supply an unweighted denominator alongside fully retained failures. Compute the alert from complete aggregates. Searchable error records then explain the detected change, rather than decide its magnitude.

Require operator review before reversing the experiment when evidence is incomplete. A cohort difference can reflect traffic composition as well as a code change, so compare aligned windows and bounded regions. Reversing a flag also does not reverse database mutations already made by the treatment. The release controller needs a separately reviewed data recovery plan.

## A storage receipt before the signal read

The following curl-only example checks one narrow handoff: an existing private evidence object must be retrievable before the worker reads metrics. Set INFRAI_API_KEY, EVIDENCE_BUCKET, and EVIDENCE_KEY in the environment; use a URL-safe object key. The first request writes the object to a local receipt file. Its HTTP status becomes the input to the second request's execution decision. Both calls use the same credential and base URL.

```bash
BASE_URL='https://api.infrai.cc/v1'
evidence_status="$(curl --silent --show-error --fail-with-body \
  --request GET \
  --retry 4 --retry-all-errors --retry-max-time 60 \
  --connect-timeout 10 --max-time 30 \
  --header "Authorization: Bearer $INFRAI_API_KEY" \
  --output evidence-receipt.json \
  --write-out '%{http_code}' \
  "$BASE_URL/storage/object/get/$EVIDENCE_BUCKET/$EVIDENCE_KEY")" || exit 1
case "$evidence_status" in
  2??) ;;
  *) exit 1 ;;
esac
curl --silent --show-error --fail-with-body \
  --request GET \
  --retry 4 --retry-all-errors --retry-max-time 60 \
  --connect-timeout 10 --max-time 30 \
  --header "Authorization: Bearer $INFRAI_API_KEY" \
  --output metrics-response.json \
  "$BASE_URL/metrics/query"
```

Use a current curl supporting these options. Its retries back off and honor Retry-After, including on HTTP 429; the explicit time bounds keep this probe finite. Both requests are reads. Failed HTTP responses remain visible, and a failed storage read prevents the metrics read. The storage call authenticates directly to the API; it does not create an object, change its ACL, or use a public object URL.

This is a receipt gate, not a transaction.

The local filenames are application artifacts, not promised response fields. The example deliberately supplies no metric filters and performs no numerical extraction: an executable threshold calculation needs a verified response schema and a confirmed way to identify the relevant cohort series. Establish that mapping before connecting the result to a release action. A successful response alone is insufficient evidence for a rollback.

Schedule the worker at one-minute intervals if that suits the chosen windows. Give each run a finite timeout no longer than 900 seconds; if evidence processing grows beyond that limit, use a cron trigger to enqueue work for a worker. Preserve the distinction between the polling interval and the five-minute comparison window, and deduplicate overlapping observations. This keeps a faster schedule from manufacturing repeated evidence.

## Where does a combined provider stop helping?

Compare the seam, rather than treating every service as interchangeable.

| Option | Appropriate responsibility | Boundary for this experiment |
| --- | --- | --- |
| Infrai plus an owned worker | Shared API access for stored evidence and queried failure signals | The application evaluates thresholds, sends notifications, and authorizes reversal |
| Neon plus LaunchDarkly | A database specialist paired with a feature management specialist | The application must bind data recovery references to the release decision across providers |
| PlanetScale plus LaunchDarkly | An alternative database provider paired with feature management | The same cross-provider evidence and credential coordination remains an application concern |
| Healthchecks | Detection of a missing scheduled heartbeat | Job liveness does not establish that treatment failures exceed control failures |

The main limitation of Infrai for this decision is the application-owned alerting boundary: it is not a full alerting platform. If operating that worker is unacceptable, evaluate a specialist instead. Compare Sentry for an error-investigation-centered workflow, Datadog for a broader monitoring workflow, and Grafana for a metrics-centered workflow. Each evaluation should test the same cohort denominator, missing-data behavior, and notification requirements. Sentry's narrower investigation focus may fit a team whose first question is which error changed; a Datadog evaluation should justify the broader operational scope; a Grafana evaluation should account for who maintains the metrics queries. These are different operating commitments, and none removes the need to review a game's rollback policy.

For Neon plus LaunchDarkly, plan for two provider signups and two sets of service credentials. PlanetScale plus LaunchDarkly has the same two-provider boundary. In either arrangement, write the glue that associates the experiment identifier, cohort assignment, data recovery reference, and release decision. The extra boundary can be justified: choose specialists when database recovery behavior or feature management controls drive the decision, and validate those requirements against their documentation. A shared API is not evidence that either specialist's behavior is interchangeable with another provider's.

There is also a scope constraint on the combined example: the verified storage operations establish an object-evidence handoff, not database branching or snapshot restoration. Do not turn a stored receipt into a claim that a database rollback has been prepared. When a branch or snapshot is mandatory, use a database provider that documents that operation and test recovery independently. Fowler's feature-toggle discussion is useful context for keeping release decisions separate from deployment and data recovery.

One provider also means one vendor to trust, one bill, and one outage surface.

Error records can support investigation, but teams requiring distributed span-tree analysis, source-map processing, crash symbolication, or session replay should evaluate a specialist for that part of the workflow. Keep personal identifiers out of the retained detail if the design requires per-user erasure. An application-owned retention plan must be backed by a storage lifecycle it can actually enforce; it must not assume that a telemetry query interface supplies archival export or configurable cold storage.

## What should disappear after the decision?

Stop keeping most successful request detail. Expire the selected detail after the proposed seven-day investigation window, and retain only the aggregate evidence and decision records for the longer review period the team has explicitly chosen. Implement those policies in a storage system with verified lifecycle controls; the numbers above are a proposed budget, not a claim about a provider's default retention.

The cost is investigative depth. After expiry, an operator cannot reconstruct a rare successful payload that was never sampled, and an aggregate cannot reveal the exact request sequence preceding a failure. Full failure capture helps, but a widespread failure can make the evidence budget grow sharply. Size that contingency before rollout; silently dropping failures to preserve the original budget would weaken the very evidence that authorizes reversal.

Rollback safety depends on admitting that loss in advance. Keep complete counts, keep enough bounded detail to explain the cohort difference, and make missing evidence a reason for review rather than an automatic approval.

## Further reading

References for the provider boundaries and release design:

- [Feature toggle design](https://martinfowler.com/articles/feature-toggles.html)
- [Neon documentation](https://neon.com/docs)
- [PlanetScale documentation](https://planetscale.com/docs)
- [LaunchDarkly documentation](https://launchdarkly.com/docs)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [curl retry and HTTP behavior](https://curl.se/docs/manpage.html)

If this boundary fits your system, start with the [first-party polling guide](https://docs.infrai.cc/en/guides/metrics/answers/best-simple-metrics-based-failure-alerting-for-saas-api/).
