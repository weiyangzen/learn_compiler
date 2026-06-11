# Research: sources/mold/test/lto-llvm2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-llvm2.sh`
Purpose: checks LLVM LTO option forwarding via both `-mllvm` and `-plugin-opt`, including unknown-option diagnostics. Important symbols/config: `exe1/2` should link, `exe3/4` must fail with “Unknown command line argument”. Dependencies/integration: driver-to-plugin argument plumbing. Risks/study notes: important for advanced optimization/debug users.
