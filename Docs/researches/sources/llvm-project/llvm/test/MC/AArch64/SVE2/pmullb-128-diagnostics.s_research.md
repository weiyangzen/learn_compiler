# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb-128-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb-128-diagnostics.s`
Purpose: negative validation for the 128-bit AES-related `pmullb` form under `+sve2-aes`, mainly rejecting `.q` misuse and MOVPRFX hazards. Integration role is validator coverage for the SVE AES extension rather than plain SVE2 integer widening multiply. Study note: feature context is crucial here; the instruction requires AES-related vector crypto support, not the generic `pmullb` family rules.
