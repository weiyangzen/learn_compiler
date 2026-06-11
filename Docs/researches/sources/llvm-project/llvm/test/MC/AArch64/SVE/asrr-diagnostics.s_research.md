# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/asrr-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/asrr-diagnostics.s`
Negative validator coverage for `asrr`, checking restricted predicate range and enforcing that the right-hand shift vector has legal element width for the chosen destination width. This file specifically guards the register-controlled predicated right-shift form.
