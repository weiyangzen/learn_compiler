# Research: sources/perfetto/infra/ui.perfetto.dev/appengine/app.yaml

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/ui.perfetto.dev/appengine/app.yaml`
- Purpose: App Engine deployment config for `ui.perfetto.dev`.
- Important configuration: Python 3.13 runtime, `F2` instances, autoscaling tuned by CPU, min/max instances, and `max_concurrent_requests`.
- Integration role: deployment wrapper for the Flask proxy app in `main.py`.
- Risks: min instance count keeps at least one instance warm/costing continuously.
