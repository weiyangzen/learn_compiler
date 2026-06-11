# Research: sources/perfetto/infra/perfetto-get.appspot.com/main.py

Source group: `group-007469-b20951e234fa`
Grouped report: `Docs/researches/groups/group-007469-b20951e234fa_research.md`

## `sources/perfetto/infra/perfetto-get.appspot.com/main.py`
Purpose: small Flask service that redirects `/` to the docs site and serves raw tool scripts from the Perfetto GitHub repository with a simple in-memory cache.

Important symbols/configuration: `BASE` points at `https://raw.githubusercontent.com/google/perfetto/main/%s`; `RESOURCES` maps public names to repo paths (`tracebox`, `traceconv`, `trace_processor`); `CACHE_TTL = 3600`; `cache` stores `CacheEntry(contents, expiration)`; `DeleteStaleCacheEntries()` evicts expired entries; `fetch_artifact()` lowercases the requested resource, validates it, fetches/caches response text, and returns it with `Content-Disposition: attachment`.

Dependencies: `Flask`, `requests`, `time`, and network access to GitHub raw content.

Integration role: provides a stable download endpoint decoupled from raw GitHub URLs, likely for bootstrap/install flows.

Risks: global in-memory cache is per-process and unsynchronized; failed or slow upstream fetches directly affect request latency; response headers omit an explicit content type on success and serve text content only; imported `base64` is unused.

Study notes: only three resources are exposed, and the service fetches source text, not binaries. Cache eviction happens opportunistically on request.
