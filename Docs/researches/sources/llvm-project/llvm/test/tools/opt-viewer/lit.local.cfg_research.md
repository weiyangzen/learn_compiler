# Research: sources/llvm-project/llvm/test/tools/opt-viewer/lit.local.cfg

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/opt-viewer/lit.local.cfg`
Purpose: lit gating for opt-viewer tests. Important configuration: requires `have_opt_viewer_modules` feature and unconditionally disables on Windows due to multiprocessing differences. Integration role: prevents known-environment failures from polluting test results. Study note: if Windows support changes, this is the first place to revisit.
