# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/AMDGPU/amdgpu-relocs.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/AMDGPU/amdgpu-relocs.yaml`
- Purpose/role: Verifies `llvm-dwarfdump` resolves AMDGPU relocations applied to `DW_AT_high_pc` fields for both 64-bit AMDGCN and 32-bit R600 objects.
- Key content: Two YAML documents emit ELF+DWARF with repeated `DW_AT_high_pc` attributes and `.rela.debug_info` entries using `R_AMDGPU_ABS64`/`ABS32`. Checks cover known/unknown machine handling and printed relocated values.
- Risks/study notes: Excellent ABI/debug relocation fixture; comments note an observed sign-extension oddity for 32-bit output.
