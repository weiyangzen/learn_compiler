# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/AArch64/DW_AT_import.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/AArch64/DW_AT_import.yaml`
- Purpose/role: YAML-generated DWARF test for readable `DW_AT_import` rendering in imported declarations.
- Key content: Creates a compile unit with several `DW_TAG_imported_declaration` DIEs importing modules/subprograms that have names, empty names, only linkage names, or no linkage names. Also runs `--verify`.
- Risks/study notes: Good fixture for fallback naming rules when resolving imported DIE targets.
