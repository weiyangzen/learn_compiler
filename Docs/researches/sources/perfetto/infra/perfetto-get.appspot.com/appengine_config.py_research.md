# Research: sources/perfetto/infra/perfetto-get.appspot.com/appengine_config.py

Source group: `group-007469-b20951e234fa`
Grouped report: `Docs/researches/groups/group-007469-b20951e234fa_research.md`

## `sources/perfetto/infra/perfetto-get.appspot.com/appengine_config.py`
Purpose: legacy App Engine vendor-path bootstrap.

Important symbols/configuration: `PATH = 'lib'`; `vendor.add(PATH)` appends vendored libraries for imports.

Dependencies: `google.appengine.ext.vendor`.

Integration role: enables import resolution from a checked-in `lib` directory if present in the deployed app.

Risks: this is tied to older App Engine packaging conventions; compatibility with `python312` is not obvious from this file alone.

Study notes: the file is tiny but signals the service may rely on vendored third-party packages rather than only runtime-installed dependencies.
