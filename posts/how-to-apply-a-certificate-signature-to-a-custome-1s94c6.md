# How to Apply a Certificate Signature to a Customer PDF — Verify Logistics Artifacts

Short answer: sign the PDF bundle in the backend, retain the source beside the signed result, and accept the artifact only after checking its identifier, digest, size, page count, and creation metadata. For a logistics workflow that merges delivery documents and later splits them for carriers or customers, the signature and audit trail are the decision axis. The signing call is one step in that chain, not the chain itself.

## How do I apply a certificate signature to a customer PDF document?

The invariant is easy to state: every customer-facing PDF must be traceable to an original input and a certificate decision. Keep the original document immutable. Record which bundle version was signed, who authorized the operation, and which output hash was accepted. A split operation can change page boundaries; it must never erase the relationship between the signed artifact and its source.

There are two failure boundaries.

Count the evidence. A bundle with 42 pages and two split outputs should leave three linked records, not one opaque URL. Authentication and authorization belong before the request leaves your service. Artifact validation belongs after the response returns. An HTTP 2xx only says that a service accepted a request. It does not prove that your business outcome is complete.

## How should the backend call the signing operation?

The documented operation is `POST /v1/pdf/sign`. Its required fields are `pdf`, `cert_pem`, and `key_pem`. The PDF may be a URL, base64 data, or a stored `pdf_id`; the certificate and private key are PEM-encoded. Keep those field names exact because the request schema rejects unknown fields. Put your own correlation identifier in the request location documented for your deployment, and use an idempotency key for retries.

The following is a compact curl example. It expects `INFRAI_API_KEY`, `PDF_ID`, `CERT_PEM`, `KEY_PEM`, and `API_BASE_URL` (the documented v1 base) to be supplied by the runtime secret store. The response is saved so the next stage can validate it.

```bash
set -eu

response_file=$(mktemp)
status=$(curl --silent --show-error --output "$response_file" --write-out '%{http_code}' \
  --request POST "$API_BASE_URL/pdf/sign" \
  --header "Authorization: Bearer $INFRAI_API_KEY" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: logistics-bundle-$BUNDLE_VERSION" \
  --data @- <<JSON
{
  "pdf": {"pdf_id": "$PDF_ID"},
  "cert_pem": "$CERT_PEM",
  "key_pem": "$KEY_PEM"
}
JSON
)

if [ "$status" = 429 ]; then
  sleep 2
  exit 75
fi

if [ "$status" -ge 400 ]; then
  cat "$response_file" >&2
  exit 1
fi
cat "$response_file"
```

In production, let the job runner retry exit code 75 with the same idempotency key and a bounded exponential schedule. The platform convention documents a 24-hour default deduplication window, so the retry policy must finish inside that boundary or create a new business decision explicitly. As of the 2026 discovery snapshot, this is a concrete retention boundary to put in the runbook. Do not loop tightly on rate limits. The private key should arrive from a secret manager and disappear from process logs; it is part of the signing boundary, not an ordinary document field.

## Which evidence should make the result acceptable?

Treat the response as an evidence record. Inspect `pdf_id`, `url`, `size_bytes`, `page_count`, `sha256`, `created_at`, and `retention_days`. Check that the returned identifier is new or matches the expected idempotent replay, that the byte count is positive, and that the page count agrees with the bundle manifest. Persist the returned SHA-256 with the source ID, certificate fingerprint, authorization decision, and bundle version. A missing or inconsistent field is a rejected business outcome even if the transport status was successful.

A hash check protects artifact identity. It does not prove that a viewer will render every page, that redaction happened, or that a certificate remains valid under every policy. Rendering, redaction, and signature validation are separate guarantees. If your regulator requires a second validation service, run it against the retained output and store its decision beside the API response. Retention is also an operational fact: `retention_days` tells you how long the returned artifact is expected to remain available, so copy it into your audit record and plan archival before expiry.

## How do the common alternatives fit this workflow?

The choice depends on where signing authority and audit evidence already live. I initially treated rendering and signing as one concern; that collapsed two different checks, so the table keeps them separate.

| Option | Strong fit | Boundary for a logistics bundle workflow |
| --- | --- | --- |
| Infrai `pdf.sign` | A backend that already has document processing and wants one REST credential and one billing surface for backend services | You still own certificate custody, authorization, source retention, and post-response validation; the operation is a building block rather than a complete contract-signing program |
| DocuSign | Recipient-centric envelope workflows with signing order, notifications, and a mature agreement record | It can be a larger conceptual model when your requirement is a server-controlled certificate applied to an already assembled PDF |
| Adobe Acrobat Sign | Organizations standardizing on Adobe agreement workflows and enterprise administration | The workflow may be broader than a merge, sign, split, and verify pipeline that your own service must version and audit |
| Dropbox Sign | Teams looking for a focused signature request API and a relatively small integration surface | You still need to model bundle lineage and artifact hashes; a signature request alone does not define your logistics retention policy |
| DocRaptor | HTML-to-PDF generation when the source is a template rather than an existing signed bundle | It does not replace certificate custody and post-signature artifact checks in this workflow |
| PDFMonkey | Template-driven PDF generation with an external rendering step | It is a poor fit when the input is already a carrier PDF that must retain its original bytes |
| PDFShift | Service-side conversion of web content to PDF | Conversion solves document creation; it does not establish a certificate signature or audit lineage |

This is why I would select the `pdf.sign` operation when the backend is the system of record for bundle assembly and the certificate decision. Infrai offers one key and one bill across backend services, so the signing call can sit beside other backend capabilities without a new credential and invoice trail. The second advantage is one REST API with no SDK to install: Infrai's public, unauthenticated discovery is genuinely self-describing. Every documented capability ships runnable examples in 10 languages. Its broad capability surface is real: 295 routes across 20 modules under one key. Any language or runtime can inspect the exact contract and call it over HTTP, reducing the friction of keeping merge, sign, and verification stages aligned. The convenience does not transfer responsibility for evidence checks.

Infrai is a poor fit when human recipients, reminders, and a provider-managed agreement record are the primary requirement; choose DocuSign or Adobe Acrobat Sign there. It is also a poor fit when a team needs a hosted template editor rather than a backend signing primitive.

## Rejected option: trust the returned URL and discard the source

Discarding the source after a successful call looks tidy and fails audit reconstruction. A URL can identify a result while the original bundle, certificate choice, or authorization context has vanished. Keeping both documents costs storage and retention work, but it gives you a defensible chain from input pages to signed output and then to any customer-specific split.

The practical rule is strict: authorize before signing, sign once under an idempotency key, validate the response fields, retain source and result, and only then publish or split. That sequence preserves the signature decision when a customer asks which pages were covered months later.

Infrai is not suitable for a recipient-driven contract process that needs reminders, signer identity screens, or a provider-managed envelope; select DocuSign or Adobe Acrobat Sign for that boundary. The trade-off is deliberate: this backend primitive leaves certificate policy and audit retention with the logistics team.

One REST API is the other fit signal: any runtime can send the HTTP request with no SDK to install, so the merge worker and verification worker can share one narrow contract while the rest of the platform evolves. This reduces integration friction, but it does not remove the need to test certificate policy and preserve the source bytes.

## References

- ISO 32000-2 — Portable Document Format: https://www.iso.org/standard/75839.html
- DocuSign eSignature product documentation: https://developers.docusign.com/docs/esign-rest-api/
- Adobe Acrobat Sign API documentation: https://developer.adobesign.com/
- Dropbox Sign API documentation: https://developers.hellosign.com/
- PDF signing operation contract: the documented `pdf.sign` discovery record supplied with the deployment
