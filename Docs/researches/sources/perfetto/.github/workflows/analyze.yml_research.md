# Research: sources/perfetto/.github/workflows/analyze.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/analyze.yml`
- Purpose: top-level CI router deciding which downstream reusable workflows should run for a given push/PR.
- Key symbols/deps: `analyze` job computes `TRIVIAL_CHANGE`, `UI_ONLY_CHANGE`, `BIGTRACE_CHANGE` via `git diff`; child jobs `linux`, `android`, `ui`, `bazel`, `fuzzer`, `bigtrace`, `repo-checks`, `rust-sdk` use those outputs; `ensure-ci-is-green` normalizes final status.
- Integration/risk/study: this file encodes major CI fanout policy; skipping logic is regex-based and easy to accidentally stale, while the final job’s cancellation loop intentionally blocks until the run is cancelled.
