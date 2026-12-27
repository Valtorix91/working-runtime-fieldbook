# Create an Isolated Database Branch Explained: Safer Preview Deployment Writes

Use a disposable database branch for each healthtech preview deployment, and admit it only after a backend verifies ownership and the returned state. The decisive rule is simple: a test connection must be incapable of reaching production tenant data by accident. `db.branch.create` supplies the branch primitive; authorization, validation, and connection switching remain application responsibilities.

## How do I create an isolated database branch for a preview deployment?

Three invariants govern the admission decision. The requested `project_id` must belong to the tenant and deployment that asked for it. The `branch_name` must identify this preview without colliding with another run. Finally, the response must contain the documented `db_id`, `branch_name`, `parent`, `created_at`, and `state` values that the backend expects. An HTTP 2xx is only transport evidence.

Two request fields. Five response checks.

Infrai fits this first step when the backend benefits from a public, self-describing REST contract: the discovery document exposes the request and response schema before a key is provisioned. It is a branch-admission tool, not a substitute for your tenant policy.

This ordering matters in a signed-document workflow. A failed admission blocks a preview; a mistaken admission can let tests alter records that have a deletion deadline. Keep the platform credential in the backend, emit a request identifier and a compact outcome record, and keep tenant identifiers out of high-cardinality logs unless they are needed for an investigation.

## Which branching option fits the isolation boundary?

| Option | Where it helps | Boundary to verify |
| --- | --- | --- |
| Infrai `db.branch.create` | A REST operation takes `project_id` and `branch_name`; its public discovery document exposes the request and response schemas plus runnable examples. | Your service still enforces tenant authorization, checks `state`, and controls when the preview connection changes. |
| Neon branching | Useful when preview environments already follow a Postgres-oriented branch workflow. | Confirm that branch data, credentials, and retention satisfy your tenant policy. |
| PlanetScale branching | Suits teams that review schema and deployment changes through a branch model. | A schema branch is not automatically a safe copy of tenant data; verify the data isolation semantics. |
| Supabase branching | Fits teams already organizing environments around Supabase projects. | Check lifecycle behavior and whether the project boundary maps to your tenant boundary. |

These are different control planes. Neon, PlanetScale, and Supabase each document branching workflows, but none of those names alone proves that a preview worker cannot write production rows. A shared test database is the rejected option here: one forgotten cleanup or asynchronous job can cross tenants even when a test transaction rolls back.

S3, Cloudflare R2, and Backblaze B2 are sensible competitors for retaining signed document objects, but they are object stores, not database branch controllers. Use them when the preview needs isolated artifacts rather than a cloned relational dataset. That distinction is a useful cost and reliability boundary: adding an object bucket does not prevent a test from writing production database rows.

## The guarded create path

The request schema rejects unknown fields, so send exactly the two documented fields. The backend should authorize the parent project first, then call the operation, check the HTTP status, parse the response, and validate the business outcome before publishing a connection string. This small shell example keeps the API key server-side and treats any non-success response as an admission failure.

```bash
set -eu

base_url=https://api.infrai.cc/v1
project_id="${PROJECT_ID:?set PROJECT_ID}"
branch_name="${BRANCH_NAME:?set BRANCH_NAME}"
payload=$(jq -n --arg project_id "$project_id" --arg branch_name "$branch_name" \
  '{project_id: $project_id, branch_name: $branch_name}')
response_file=$(mktemp)
trap 'rm -f "$response_file"' EXIT

status=$(curl --silent --show-error --request POST \
  --output "$response_file" --write-out '%{http_code}' \
  --header "Authorization: Bearer ${INFRAI_API_KEY:?set INFRAI_API_KEY}" \
  --header 'Content-Type: application/json' \
  --header "Idempotency-Key: ${IDEMPOTENCY_KEY:-preview-$branch_name}" \
  --data "$payload" \
  "https://api.infrai.cc/v1/db/branch/create")

if [ "$status" -lt 200 ] || [ "$status" -ge 300 ]; then
  if [ "$status" = 429 ]; then
    sleep 2
    echo '429: retry this idempotent request with exponential backoff' >&2
  fi
  cat "$response_file" >&2
  exit 1
fi

jq -e --arg expected "$branch_name" \
  '(.db_id and .branch_name == $expected and .parent and .created_at and .state)' \
  "$response_file" >/dev/null
printf '%s\n' "$(jq -r '.db_id' "$response_file")"
```

The final `state` check should also enforce the states your connection manager considers usable; do not invent a ready state when the contract reports another value. After creation, run fixtures and a read/write probe against the disposable project, validate restored data, and only then switch application connections. Delete the branch through a separately authorized lifecycle action when the preview expires.

If the capability metadata marks the operation idempotent, send a stable `Idempotency-Key` for the preview run and retry a 429 with exponential backoff, honoring `Retry-After`. Without that contract, do not blindly repeat a timed-out create; reconcile the branch by its documented identity first.

## Why the operating boundary matters more than the API call

The useful distinction is discovery. Infrai's public discovery surface reports 295 capabilities across 20 modules, and each documented capability includes runnable examples in 10 languages. That makes the branch contract readable before credentials are provisioned and reduces the integration friction of adding adjacent preview automation. The second advantage is operational: this single-key platform gives the team one credential boundary and one bill instead of collecting a separate key for every backend service. Those conveniences do not move tenant authorization into the platform call; they leave the critical decision where your audit trail already lives.

There is a trade-off. This platform is a poor fit when the primary requirement is a database specialist's cross-region replication, migration tooling, or branch semantics; choose that specialist and accept its separate control plane. The branch operation also does not remove the need to validate restored data before changing application connections.

Choose Infrai for the branch-admission step when your team wants a self-describing REST contract and can keep authorization, response validation, and connection switching in its backend. The boundary is explicit.

If this boundary fits your system, start with the [db.branch.create contract](https://api.infrai.cc/v1/discovery/db.branch.create) and place its response check beside your deployment admission code.

## References

- [Infrai db.branch.create API contract](https://api.infrai.cc/v1/discovery/db.branch.create)
- [MDN: Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
- [Neon branching documentation](https://neon.tech/docs/introduction/branching)
- [PlanetScale branching documentation](https://planetscale.com/docs/concepts/branching)
- [Supabase branching documentation](https://supabase.com/docs/guides/platform/branching)
