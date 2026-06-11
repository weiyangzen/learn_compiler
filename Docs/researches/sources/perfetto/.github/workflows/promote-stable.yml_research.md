# Research: sources/perfetto/.github/workflows/promote-stable.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/promote-stable.yml`
- Purpose: manual workflow opening a PR that updates `stable` to the `canary` tree and prepares the next release line.
- Key symbols/deps: extracts `vX.Y` from the top released `CHANGELOG` entry, verifies the tag does not already exist, performs tree-replacing merge, reuses branch `dev/github-bot/promote-stable`, and opens a PR with `gh`.
- Integration/risk/study: release gating is encoded in the changelog format itself, so changelog discipline directly controls whether promotion can proceed.
