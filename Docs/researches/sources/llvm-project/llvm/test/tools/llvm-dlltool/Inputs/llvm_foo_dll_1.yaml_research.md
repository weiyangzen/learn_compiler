# Research: sources/llvm-project/llvm/test/tools/llvm-dlltool/Inputs/llvm_foo_dll_1.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dlltool/Inputs/llvm_foo_dll_1.yaml`
- Purpose/role: COFF YAML fixture for one LLVM-style import-library object on AMD64 containing import descriptor pieces and DLL name.
- Key content: `.idata$2` with three relocations into `.idata$4`, `.idata$5`, `.idata$6`; defines `__IMPORT_DESCRIPTOR_foo`, `__NULL_IMPORT_DESCRIPTOR`, and `foo_NULL_THUNK_DATA`.
- Risks/study notes: Useful for comparing LLVM-generated import-library member layout against GNU-style fixtures.
