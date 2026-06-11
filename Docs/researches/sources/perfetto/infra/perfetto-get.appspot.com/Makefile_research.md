# Research: sources/perfetto/infra/perfetto-get.appspot.com/Makefile

Source group: `group-007469-b20951e234fa`
Grouped report: `Docs/researches/groups/group-007469-b20951e234fa_research.md`

## `sources/perfetto/infra/perfetto-get.appspot.com/Makefile`
Purpose: minimal operator Makefile for local testing and deployment of the `perfetto-get.appspot.com` App Engine service.

Important symbols/configuration: `test` runs `dev_appserver.py .`; `deploy` runs `gcloud app deploy app.yaml --project perfetto-get`; `.PHONY` marks both targets.

Dependencies: Google App Engine dev server and `gcloud` CLI.

Integration role: developer entrypoint around the adjacent App Engine config and Flask app.

Risks: no environment validation, no dependency install step, and deployment is hard-coded to project `perfetto-get`.

Study notes: this file shows the service is intended to be deployed independently from the main site app.
