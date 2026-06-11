# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p3/luti6-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p3/luti6-diagnostics.s`
Negative coverage for SME2.3 `luti6`, pinning several operand families: single-result byte form, 4-vector halfword results from paired tables plus lane, and 4-vector byte results from `zt0` plus a 3-register range. It also hardens movprfx hazard diagnostics, invalid `zt` selection, vector-count/stride checks, and lane bounds, so it documents the instruction’s complex operand grammar.
