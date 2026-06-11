# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1b-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ldff1b-diagnostics.s`
Negative diagnostics for first-fault byte loads `ldff1b`. It validates `p0..p7`, scalar+scalar base+index without shift, scalar+vector rules for `.s` and `.d` destinations, vector+immediate bounds `[0, 31]`, and `movprfx` rejection; this file mainly documents the operand grammar for first-fault addressing.
