# Research: sources/perfetto/.github/workflows/finalize-release.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/finalize-release.yml`
- Purpose: manual post-LUCI workflow attaching release artifacts to an existing draft GitHub release.
- Key symbols/deps: validates `version` input against `^v[0-9]+\.[0-9]+$`, checks out the tag, verifies draft release existence with `gh`, installs gcloud, runs `tools/release/package-github-release-artifacts`, uploads staged zips.
- Integration/risk/study: this is the GitHub-side finish step after external build infrastructure; idempotency is explicit via `gh release upload --clobber`.
