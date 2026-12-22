# Ask Docs Search 2026: Semantic Embeddings and Keyword Proof for Media Hiring

## TL;DR

For a media company scoring applicants against a job rubric, an ask-your-docs SaaS help center built with Node.js needs a portable semantic search design: lexical search supplies exact evidence, embeddings supply paraphrase coverage, and a small architecture layer decides how their scores combine. Keep the candidate, rubric, and document identifiers independent of any search provider. Emit retrieval telemetry as bounded counters and sampled traces, because every label becomes cardinality and every retained byte becomes a line item.

The decision is not “embeddings versus keywords.” It is which signal can prove a rubric claim, under a provider change, a deletion request, or a model refresh. A candidate saying “ran a newsroom desk” should meet a rubric phrase such as “managed editorial operations”; a certification number should still match exactly.

## What evidence must a hiring search return?

The corpus in this scenario contains transcripts, portfolios, and structured application fields. Each chunk carries a tenant ID, candidate ID, source revision, and an access policy. The query is a rubric item, not a chat prompt. The result therefore needs a quote, its source revision, and a score explanation that a reviewer can inspect. A bare similarity value is weak evidence.

I model each hit as `(candidate_id, chunk_id, revision, lexical_score, semantic_score)`. Scores are normalized within a query batch, then combined with a deterministic rule. Exact tokens can receive a floor; semantic similarity can fill recall gaps. The rule is versioned beside the index metadata, so a re-index does not silently change a hiring decision.

A useful first test is deliberately small: 60 rubric claims labeled by two reviewers, including names, dates, acronyms, and paraphrases. Measure recall at 5, false evidence rate, and the fraction of results whose revision is still authorized. The last metric catches a security failure that a relevance chart misses.

## Should ask-docs semantic search use embeddings or keyword search?

Lexical retrieval has a stable contract: text in, ranked documents out, with analyzers and tokenization as explicit configuration. Its weakness is vocabulary mismatch. Embeddings improve that mismatch, but the vector dimension, distance function, model version, and normalization become part of the data contract. A provider migration that changes any of those fields requires a new index and a comparison run.

The portable boundary is an internal interface, not a shared database schema.

Keep it boring.

```bash
curl -X POST https://search.example.test/v1/ai/rerank \
  -H 'content-type: application/json' \
  -d '{"tenant_id":"newsroom-7","query":"managed editorial operations","top_k":5,"signals":["lexical","semantic"],"policy_revision":"2026-01"}'
```

The adapter translates that request into the selected engine and returns the same evidence shape. Elasticsearch, OpenSearch, and Meilisearch expose different indexing and ranking controls; that difference is precisely why the adapter must own field names, analyzer settings, and timeout behavior. Naming three engines does not make them interchangeable. A contract test does: feed the same frozen corpus, assert required fields, and record recall and latency bands rather than expecting identical ranks.

## How do you keep telemetry from becoming the largest dataset?

I count cardinality before adding a label. `tenant_id` and `provider` are bounded in this service; raw query text and candidate ID are not. The latter belong in a sampled, access-controlled trace, with hashing or redaction where policy requires it. Counters should answer operational questions such as “how often did semantic retrieval time out?” They should not become a copy of the application database.

Retention math stays visible: 2,000 retrievals per hour at 900 bytes per event is about 43 MB per day before indexes and replicas. A 14-day window is roughly 600 MB of event payload. That estimate is intentionally plain; it lets the team choose sampling rates and storage tiers before an observability bill surprises them.

The trade-off is concrete. Sampling every tenth trace preserves a useful failure trail while reducing payload volume, but it can hide a rare tenant-specific error. Keep unsampled counters for rates, and trigger temporary tail sampling when an error budget is crossed. Record the sampling decision so an auditor can tell whether a missing trace was dropped by policy or never emitted.

Start with lexical retrieval as the reference path. Add semantic candidates behind a flag, log both result sets, and have reviewers label disagreements without seeing the provider name. Compare evidence quality, authorization failures, p95 latency, and index rebuild time. If the embedding model changes, dual-write a new vector field and run the frozen 60-claim set before switching reads.

Deletion is part of the rollout. A candidate withdrawal must remove lexical documents, vector records, caches, and traces according to the same revision token. A periodic reconciliation job can report orphaned revisions; it should not invent replacement evidence.

The final decision rule can remain compact: require one authorized lexical or semantic quote for a rubric claim, prefer exact identifiers when present, and send unresolved conflicts to a reviewer. This gives the media hiring team a defensible path through vocabulary differences while keeping the retrieval boundary portable.

That boundary matters.

## Sources

- https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
- https://github.com/BerriAI/litellm
- https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html
- https://docs.opensearch.org/latest/
- https://www.meilisearch.com/docs/learn/getting_started/quick_start
