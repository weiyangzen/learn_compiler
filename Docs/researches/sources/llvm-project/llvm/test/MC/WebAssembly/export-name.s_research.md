# Research: sources/llvm-project/llvm/test/MC/WebAssembly/export-name.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/export-name.s`
Purpose: verifies `.export_name` printing and object export/linking metadata. Important symbols are `foo`, `square`, `mid$dollar`, and `mid?question`; `obj2yaml` checks the EXPORT section names and that the linking symbol table marks each function `EXPORTED`. Risk: export ordering is significant. Study note: the assembly printer normalizes the export target to a quoted string even when the source uses an identifier.
