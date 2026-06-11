# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/lit.local.cfg

Source group: `group-007061-a4e4e1a374a2`
Grouped report: `Docs/researches/groups/group-007061-a4e4e1a374a2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/lit.local.cfg`
Purpose: gate the ARM `llvm-mca` test directory so it only runs when LLVM was built with ARM enabled.

Important symbols/configuration: `config.root.targets` is queried; if `"ARM"` is absent, `config.unsupported = True` disables the local test set.

Dependencies: LLVM’s `lit` configuration object and the target list populated by the build.

Integration role: prevents false failures on non-ARM builds and keeps the ARM-specific `.s` tests self-contained under this directory.

Risks: the check assumes `config.root.targets` contains `"ARM"` as a comparable member/string fragment; if that representation changes, gating could silently misbehave.

Study notes: this file is minimal but important infrastructure, because every sibling test depends on it for correct test-suite selection.
