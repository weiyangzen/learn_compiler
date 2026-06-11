# Research: sources/perfetto/infra/ci/frontend/Makefile

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/frontend/Makefile`
Purpose: build/test/deploy driver for the App Engine frontend.

- Imports shared config from `../config.py`.
- `test` launches the local dev App Engine server after `gcloud auth application-default login --impersonate-service-account ...`.
- `deploy` runs `gcloud app deploy` for `app.yaml` and `cron.yaml`.
- Generates local copies of `config.py`, `common_utils.py`, and browser `static/config.js`.
- Downloads pinned Mithril `1.1.6` with a SHA1 check.
- Integration role: prepares the frontend package and manages deployment to App Engine.
- Risk/study note: vendored third-party asset pinning is manual; local copied config/modules can drift if targets are bypassed.
