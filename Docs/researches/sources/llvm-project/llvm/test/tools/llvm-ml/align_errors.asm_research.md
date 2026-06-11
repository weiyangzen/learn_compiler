# Research: sources/llvm-project/llvm/test/tools/llvm-ml/align_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/align_errors.asm`
Purpose: negative tests for invalid struct `ORG` usage. Important symbols/configuration: checks rejection of negative `ORG` inside a struct and rejection of initializing an instance of a type declared with `ORG`. Dependencies/integration: ties semantic validation to source locations. Risks/study notes: the second rule implies `ORG`-based structs are layout-only and not safely instantiable.
