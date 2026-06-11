# Research: sources/perfetto/.github/workflows/cut-canary.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/cut-canary.yml`
- Purpose: manual release-management workflow opening a PR that updates `canary` to match `main`’s tree while preserving branch history.
- Key symbols/deps: mints GitHub App token, checks out `canary`, fetches `main`, uses `git merge -s ours` plus `git read-tree`, reuses branch `dev/github-bot/cut-canary`, and opens a PR via `gh`.
- Integration/risk/study: implements a tree-replacing merge policy described in comments; correctness depends on maintainers merging with a merge commit, not squash/rebase.
