# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/rax1-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rax1-diagnostics.s`
Purpose: negative tests for SHA3-related `rax1` under `+sve2-sha3`, rejecting non-`.d` widths and use after `movprfx`. Integration role is validator coverage for crypto instructions that are not part of plain SVE2 integer arithmetic. Study note: the feature context is important; the `RUN` line targets `sve2-sha3`, not generic SVE2.
