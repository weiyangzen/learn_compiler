# Research: sources/perfetto/infra/ui.perfetto.dev/appengine/main.py

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/ui.perfetto.dev/appengine/main.py`
- Purpose: Flask app that serves `ui.perfetto.dev` by proxying assets from a public GCS bucket.
- Important symbols/configuration: `BUCKET_NAME = 'ui.perfetto.dev'`; `version_redirect()` normalizes `/vX.Y.Z` to `/vX.Y.Z/`; `REQ_HEADERS`/`RESP_HEADERS` whitelist proxied headers; `CACHE_CONTROL` vs `CACHE_CONTROL_INDEX_HTML` differentiate cacheability.
- Dependencies: `flask`, `requests`, public GCS endpoint `https://commondatastorage.googleapis.com/`.
- Integration role: thin frontend for static UI artifacts, preserving compression and object metadata while overriding cache policy for entry HTML.
- Risks: no explicit request timeout/retry logic; only GET is supported; any non-200 bucket response is passed through as an abort status.
- Study notes: `req.raw.decode_content = False` preserves gzipped payloads when the client asked for them.
