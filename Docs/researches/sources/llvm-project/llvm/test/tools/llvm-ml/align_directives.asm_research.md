# Research: sources/llvm-project/llvm/test/tools/llvm-ml/align_directives.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/align_directives.asm`
Purpose: tests `ALIGN`, `ORG`, `EVEN`, and struct-layout behavior in `llvm-ml`. Important symbols/configuration: section-level `ALIGN`/`ORG`, `align_struct` and `org_struct` with offset queries through generated `MOV` immediates, and data instantiation checks with `.zero` padding. Dependencies/integration: validates both emitted GAS directives and internal struct layout/offset computation. Risks/study notes: `ORG` in structs creates nonmonotonic logical offsets, which later affects initialization legality and field access rules.
