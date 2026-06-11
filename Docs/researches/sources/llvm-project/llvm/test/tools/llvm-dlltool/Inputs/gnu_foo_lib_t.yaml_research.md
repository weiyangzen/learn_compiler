# Research: sources/llvm-project/llvm/test/tools/llvm-dlltool/Inputs/gnu_foo_lib_t.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dlltool/Inputs/gnu_foo_lib_t.yaml`
- Purpose/role: COFF YAML fixture for the import-name member holding the DLL name.
- Key content: `.idata$4`, `.idata$5`, `.idata$7` with `.idata$7` containing `foo.dll\0`; exports `__foo_lib_iname`.
- Risks/study notes: Completes the GNU import-library triplet with header/thunk/name members.
