# Research: sources/perfetto/.github/workflows/sync-protos.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/sync-protos.yml`
- Purpose: scheduled/manual automation to regenerate protobuf-derived artifacts and open/update a PR when outputs change.
- Key symbols/deps: uses GitHub App auth, optionally installs `gh`, generates `out/proto_sync`, runs `tools/gen_all --protos`, checks `git status`, closes stale PRs/branch, then uses `peter-evans/create-pull-request`.
- Integration/risk/study: this codifies generated-file freshness as a bot-owned branch/PR flow; it is safe against stale PR buildup by explicitly closing and deleting previous sync branches.
