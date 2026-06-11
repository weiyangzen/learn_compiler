# Research: sources/llvm-project/llvm/test/tools/llvm-ml/struct_alignment.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/struct_alignment.asm`
Purpose: tests alignment behavior for `FWORD` and nested structs with explicit struct alignment. Important symbols/configuration: `FOO STRUCT 8`, `BAZ`, `FOOBAR STRUCT 8`, and expected `.zero` padding placement. Dependencies/integration: struct-size/layout calculator and initializer emitter. Risks/study notes: confirms alignment applies between fields and at struct end, but not when field size is already below alignment constraints in certain nested cases.
