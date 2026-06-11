# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/expand-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/expand-diagnostics.s`
Diagnostic coverage for `expand`, the counterpart to `compact` using plain restricted predicates. It checks width mismatches across `.b/.h/.s/.d`, rejects `/z` and `/m` predicate modifiers, enforces `p0..p7`, and verifies `movprfx` unpredictability.
