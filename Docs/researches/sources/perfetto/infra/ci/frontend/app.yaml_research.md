# Research: sources/perfetto/infra/ci/frontend/app.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/frontend/app.yaml`
Purpose: App Engine service definition for the CI frontend.

- Python 3.12 runtime, service `default`.
- Serves `/` as static `index.html`, `/static/` as static directory, and routes `/gh/.*` to the Python app.
- `secure: always` and 301 redirect for root HTTP.
- Integration role: splits static UI delivery from backend GitHub/metrics API handlers.
- Study note: only `/gh/*` hits application code.
