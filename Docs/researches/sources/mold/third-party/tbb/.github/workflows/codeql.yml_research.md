# Research: sources/mold/third-party/tbb/.github/workflows/codeql.yml

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/.github/workflows/codeql.yml`
Runs GitHub CodeQL on `master` pushes, PRs to `master`, and a weekly Monday schedule for both `cpp` and `python`. Key pieces are `step-security/harden-runner`, `actions/checkout`, `github/codeql-action/init`, `autobuild`, and `analyze`, with `security-events: write` for SARIF upload. Integration role is repository security scanning only; main risk is reliance on `autobuild`, which can miss nonstandard native build steps.
