# Research: sources/perfetto/.github/workflows/ui-tests.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/ui-tests.yml`
- Purpose: reusable UI CI workflow building the web UI, publishing preview artifacts, running unit/integration tests, checking formatting, and uploading test artifacts.
- Key symbols/deps: uses `ui/build`, `ui/run-unittests`, `ui/run-integrationtests`, `ui/format-sources`; uploads both preview build and test artifacts to GCS; comments PRs with a persistent marker comment.
- Integration/risk/study: depends on self-hosted runners with Xvfb/OpenGL; visible TODO/debug step (`glxinfo -B`) suggests ongoing runner graphics diagnostics.
