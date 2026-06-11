# Research: sources/perfetto/.github/workflows/bigtrace-tests.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/bigtrace-tests.yml`
- Purpose: conditional Bigtrace UI build workflow that publishes artifacts and comments PRs with a build URL.
- Key symbols/deps: builds `ui/build --bigtrace`, uploads `out/ui/ui/dist` to GCS, exports `BIGTRACE_BUILD_URL`, then uses `actions/github-script` to append/update a marker comment.
- Integration/risk/study: only triggered when `analyze.yml` detects `ui/src/bigtrace/` changes; comment accumulation is append-only, so PR comments can grow over time.
