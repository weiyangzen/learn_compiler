# Research: sources/perfetto/infra/ci/common_utils.py

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/common_utils.py`
Purpose: shared CI helper library for auth, secrets, GitHub tokens, HTTP requests, timestamps, and logging.

- Caches Google OAuth2 creds in `cached_oauth2_creds`; `SCOPES` is a mutable global callers are expected to populate.
- Secret/GitHub helpers:
  - `get_secret`
  - `get_github_installation_token`
  - `get_github_registration_token`
- HTTP helpers:
  - `req_async` runs `req` in a thread pool.
  - `req` builds authenticated JSON requests, optionally returning Firebase ETags and raising `ConcurrentModificationError` on HTTP 412.
- Utility helpers: `parse_iso_time`, `utc_now_iso`, `defer`, `init_logging`.
- Dependencies include `google.auth`, `requests`, `jwt`, asyncio, and config constants.
- Risks/study notes: `req` assumes `SCOPES` is populated before use and unconditionally writes `Authorization`; `headers={}`-style mutable defaults are avoided here except elsewhere; error handling outside status 200/412 is generic.
