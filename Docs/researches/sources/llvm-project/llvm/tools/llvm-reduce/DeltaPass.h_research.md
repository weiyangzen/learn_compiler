# Research: sources/llvm-project/llvm/tools/llvm-reduce/DeltaPass.h

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/DeltaPass.h`
- Purpose: defines the descriptor for one reducer pass.
- Key symbols/config: `struct DeltaPass` stores a stable pass name, a reducer entry function `void (*)(Oracle &, ReducerWorkItem &)`, and a human-readable description.
- Integration, risks, study notes: this is the glue type used by `DeltaManager` and the macro-generated pass registries; the function-pointer signature shows every pass is driven by an `Oracle` and mutates a `ReducerWorkItem`.
