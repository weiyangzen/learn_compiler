# Research: sources/perfetto/infra/gae-internal/app.yaml

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/gae-internal/app.yaml`
Purpose: App Engine config for an internal Flask service.

- Python 3.12 runtime, Gunicorn entrypoint `main:app`.
- `instance_class: F1`, automatic scaling capped at `2` instances.
- Integration role: deployment wrapper for the internal extension-serving app.
- Study note: very small instance class suggests lightweight request handling.
