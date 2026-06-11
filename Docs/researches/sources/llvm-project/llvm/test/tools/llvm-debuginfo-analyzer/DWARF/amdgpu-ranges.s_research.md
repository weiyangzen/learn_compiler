# Research: sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/DWARF/amdgpu-ranges.s

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/DWARF/amdgpu-ranges.s`
- Purpose/role: AMDGPU-specific regression for correct `DW_AT_ranges` handling and exclusive `high_pc` scope ends.
- Key content: Full AMDGPU shader assembly plus DWARF5 loclists/abbrev/info/rnglists. FileCheck asserts two lexical/inlined ranges and ensures address `0x114` appears only at the enclosing scope.
- Risks/study notes: Useful cross-target comparison with the x86 ranges test; also exposes GPU-specific instruction stream and 64-bit DWARF address/range encodings.
