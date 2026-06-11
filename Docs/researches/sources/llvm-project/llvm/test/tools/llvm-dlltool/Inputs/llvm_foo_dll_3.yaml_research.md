# Research: sources/llvm-project/llvm/test/tools/llvm-dlltool/Inputs/llvm_foo_dll_3.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dlltool/Inputs/llvm_foo_dll_3.yaml`
- Purpose/role: Companion LLVM import-library COFF fixture for null thunk data on AMD64.
- Key content: Provides zeroed `.idata$5` and `.idata$4` sections and exports `foo_NULL_THUNK_DATA`.
- Risks/study notes: Another piece of import-library section choreography; no relocations here.
