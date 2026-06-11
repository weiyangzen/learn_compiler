# Research: sources/perfetto/infra/perfetto-get.appspot.com/app.yaml

Source group: `group-007469-b20951e234fa`
Grouped report: `Docs/researches/groups/group-007469-b20951e234fa_research.md`

## `sources/perfetto/infra/perfetto-get.appspot.com/app.yaml`
Purpose: App Engine deployment manifest for the `perfetto-get` service.

Important symbols/configuration: `runtime: python312`; `basic_scaling` with `max_instances: 2` and `idle_timeout: 60m`; single catch-all handler routes all URLs to `main.app`, forces HTTPS via `secure: always`, and uses HTTP 301 redirects.

Dependencies: App Engine standard environment and the WSGI app object `app` in `main.py`.

Integration role: binds incoming traffic to the Flask handler and establishes scaling/runtime behavior.

Risks: all requests hit one handler; misbehavior in `main.py` affects the whole service. Runtime and legacy support files should stay consistent with the actual deployment environment.

Study notes: the handler config complements `main.py`’s own redirect logic; App Engine enforces HTTPS before the app sees most traffic.
