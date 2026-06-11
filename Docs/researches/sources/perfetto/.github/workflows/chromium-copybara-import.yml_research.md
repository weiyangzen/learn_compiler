# Research: sources/perfetto/.github/workflows/chromium-copybara-import.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/chromium-copybara-import.yml`
- Purpose: PR workflow that ensures Copybara import PR bodies include `GitOrigin-RevId` so merge commits preserve chromium provenance.
- Key symbols/deps: gated to `github.head_ref == 'dev/copybara/chromium_tmp'`; uses `actions/github-script` to scan PR commits, patch PR body, and verify the resulting merge message contains the rev ID.
- Integration/risk/study: tightly scoped automation for a single import branch; failures are correctness-preserving because they stop the PR rather than silently dropping origin metadata.
