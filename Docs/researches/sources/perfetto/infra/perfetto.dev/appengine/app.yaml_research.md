# Research: sources/perfetto/infra/perfetto.dev/appengine/app.yaml

Source group: `group-007469-b20951e234fa`
Grouped report: `Docs/researches/groups/group-007469-b20951e234fa_research.md`

## `sources/perfetto/infra/perfetto.dev/appengine/app.yaml`
Purpose: App Engine manifest for the `perfetto.dev` serving app.

Important symbols/configuration: `runtime: python38`; `instance_class: B1`; `basic_scaling` with up to 4 instances and 10-minute idle timeout.

Dependencies: App Engine standard environment and the Flask app in the sibling `main.py`.

Integration role: runtime container for the static-site proxy service that reads from GCS.

Risks: runtime is older than the `perfetto-get` app’s Python 3.12 config, so operational assumptions differ across services.

Study notes: this file is intentionally minimal because most routing is handled in application code.
