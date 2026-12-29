# How to Abort Incomplete Multipart Uploads (Before Retrying ZIP Export Downloads)

Short answer: treat a large export as deliverable only after every multipart part is present, the completion operation succeeds, and a metadata check confirms the final object. If generation fails, abort that upload attempt before retrying. Attach one deletion deadline to the export job, its stored object, and any unfinished attempt.

This is a release gate, not a download trick. A browser retry cannot repair a ZIP whose upload stopped after part 7 of 9. The worker has to prove completion first, then issue a private signed link, and finally record when the object must be deleted.

## How can an incomplete multipart export upload cause a corrupted ZIP download?

Multipart upload separates progress from publication. Each successful part establishes one piece of state; it does not establish that the object exists as a readable archive. The final complete call is the commit boundary. Exposing a link before that call succeeds turns an intermediate state into a customer-facing artifact.

Completion comes first.

Use an explicit manifest for the export. Suppose one job contains 120 signed documents and produces nine parts. The manifest records the expected document set, part numbers, and deletion deadline. If generation stops after document 83, the remaining 37 documents are a producer failure, even if the first seven part requests returned success. A new download request does not fill that gap.

There are two checks after completion. A `HEAD`-style metadata request confirms that the final object is present and reports its stored properties. Archive validation confirms that the ZIP can be opened and that the manifest is represented. These checks answer different questions; a successful metadata response is not proof that the archive contains every expected document.

Notify the user only after both checks pass. Keep the notification event downstream of the acceptance decision, so a queue replay cannot announce an object that is still being assembled.

## How should one deletion deadline cover retries and fragments?

Define the deadline in the application before selecting a lifecycle rule. As an illustrative capacity calculation, 40 archives per day at 25 MiB each, retained for seven days, produce 7,000 MiB of completed-object residency (40 × 25 × 7). Failed attempts and duplicate retries add to that figure until they are explicitly resolved.

Retries need identities. Persist an upload-attempt identifier before writing parts, and make the completion record idempotent in the storage contract or in the worker's database. When the outcome of a completion request is uncertain, reconcile that attempt first. Starting another attempt without resolving the old one creates two retention obligations.

Count both attempts.

If generation or upload fails midway, call the provider's abort operation and record its result. There is no automatic fragment-cleanup rule in the facts for this workflow, so an abort is a required outcome, not an optional housekeeping task. A lifecycle policy measured in days also cannot promise an hourly deletion instant; keep the exact deadline in application state and verify deletion through a controlled job.

The access deadline is separate. A signed URL limits use of a link, while deletion removes the stored object. Cache directives can influence intermediary behavior, but they cannot retract a file already downloaded by a recipient. That distinction belongs in the export contract.

## What is the smallest safe verification request?

Use a private object and a signed download URL. The platform bearer credential belongs on the metadata request only; it must never be sent to the returned signed URL. This example checks the final object and then downloads it for local ZIP validation. Set INFRAI_API_BASE to the trusted platform API base ending in /v1, EXPORT_BUCKET to the bucket, EXPORT_KEY to the URI-encoded object key, and EXPORT_DOWNLOAD_URL to a GET-signed URL for that same object. The local verification copy also needs a deletion deadline.

```bash
curl --fail-early --fail-with-body --request GET \
  --header "Authorization: Bearer ${INFRAI_API_KEY:?Set the API credential}" \
  --retry 4 --retry-max-time 120 \
  --url "${INFRAI_API_BASE:?Set the trusted API base ending in /v1}/storage/object/head/${EXPORT_BUCKET:?Set the bucket}/${EXPORT_KEY:?Set the encoded object key}" \
  --next \
  --fail-with-body --request GET \
  --retry 4 --retry-max-time 120 \
  --output export.zip \
  --url "${EXPORT_DOWNLOAD_URL:?Set a GET-signed URL for the completed object}"
```

The first request uses the documented GET method for the object-head capability and fails on an HTTP error. Curl's bounded retry handles transient failures, including HTTP 429, with exponential backoff and support for Retry-After. It does not make an incomplete upload complete. The second request starts a new transfer context, so the bearer header is not copied to the signed URL. The fail-early option stops the sequence on a failed metadata request. Inspect the returned metadata and any application-level error, validate the ZIP, and check the command status before emitting the ready event. A partial local file must never become the deliverable.

Do not rebuild the signed URL by decoding and re-encoding its path. RFC 3986 defines percent-encoding rules, and a changed byte sequence can address a different object. Also keep the query string out of ordinary logs; it is an access credential for the lifetime of the signature.

## Which storage contract fits this retention boundary?

Amazon S3, Cloudflare R2, and Alibaba Cloud OSS are credible native choices, but their multipart and retention details remain provider-specific. An S3-shaped request is not evidence that completion, abort behavior, lifecycle timing, and immutability guarantees are identical.

| Option | Useful fit | Boundary to verify |
| --- | --- | --- |
| Amazon S3 | Teams willing to own the S3 multipart and lifecycle contract directly. | Confirm completion reconciliation, abort handling, and any required object-lock or versioning controls. |
| Cloudflare R2 | Workloads already placed in R2 and aligned with its documented multipart behavior. | Check retention semantics and operational cleanup rather than inferring them from API similarity. |
| Alibaba Cloud OSS | Deployments whose region and provider integration are already OSS-centric. | Test failed-attempt cleanup and deadline behavior against the export policy. |
| A common REST capability layer | Services that need to change a supported backing vendor without rewriting the worker. | Ensure the common contract expresses the integrity, access, and deletion controls the job requires. |

Infrai fits the last row when a team values one REST API and one credential across backend services, with a unified invoice. Switching the supported vendor behind a capability does not change the worker's code. Its public discovery surface exposes request schemas and runnable examples, so the worker can inspect the completion contract before integration. This is a practical supporting advantage for a workflow whose publication decision depends on a precise response. The trade-off is the common contract's narrower scope: existing objects still need a separate migration plan, while cross-region replication, versioning, object lock, conditional writes, and browser CORS configuration belong in the selection review. Its minimum lifecycle period is 1 day, and unfinished multipart fragments require explicit aborts. This layer is not suitable for a workflow that requires storage-level WORM or recoverable versions; evaluate a native provider contract with those guarantees instead.

Those limits are selection criteria. Permanent public links are unsuitable for this private signed-document workflow, and metadata cannot be queried server-side as an arbitrary deadline index. Keep due dates in an application table that can enumerate jobs needing deletion.

## A rollout that leaves an audit trail

Start with one export class and exercise four paths: a complete upload, a missing part, a generation failure, and an uncertain completion response. For each path, record whether the worker delivered, reconciled, or aborted the attempt. A ready notification requires a completed object plus archive validation; a deletion task requires a known object key and deadline.

Keep telemetry bounded. A metric with 3 outcomes, 2 upload modes, and 4 vendor labels has at most 24 combinations. Adding 10,000 export identifiers would raise that bound to 240,000. These are proposed label counts, not measured series counts. Keep identifiers in the controlled audit table; sample verbose diagnostics instead. Sampling reduces diagnostic volume but can omit the failed attempt needed for investigation, so completion, abort, and deletion evidence must remain complete. Every retained log line consumes bytes.

Audit events stay.

The migration decision is therefore concrete: keep the worker's manifest and deadline contract stable, place completion and HEAD validation before publication, abort every failed attempt, and choose a provider or common layer only after its missing guarantees are owned elsewhere. The ZIP link is the final consequence of those decisions, not the place to discover them.

## Sources

References for the provider contracts, caching boundary, and URI handling:

- [Amazon S3 multipart upload overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [Cloudflare R2 multipart objects](https://developers.cloudflare.com/r2/objects/multipart-objects/)
- [Alibaba Cloud OSS multipart upload](https://www.alibabacloud.com/help/en/oss/user-guide/multipart-upload)
- [MDN Cache-Control reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control)
- [RFC 3986: URI Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986)
