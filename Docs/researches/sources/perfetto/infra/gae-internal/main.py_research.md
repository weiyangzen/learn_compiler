# Research: sources/perfetto/infra/gae-internal/main.py

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/gae-internal/main.py`
Purpose: minimal Flask proxy serving files from a GCS bucket with CORS restrictions.

- Enables CORS for `https://ui.perfetto.dev` and `http://localhost:10000`.
- Hardcodes `BUCKET_NAME = "perfetto-ui-internal"` and `BASE_PREFIX = "extension-server-v1"`.
- `serve(path)` normalizes paths with `posixpath.normpath`, rejects traversal/absolute-path attempts, checks blob existence, downloads bytes, and returns the blob’s content type.
- Integration role: controlled HTTP frontend over GCS-stored extension assets.
- Risks/study notes: every request performs existence check plus full download; no caching headers or streaming behavior are visible; path traversal handling is explicit and is the main security-sensitive logic.
