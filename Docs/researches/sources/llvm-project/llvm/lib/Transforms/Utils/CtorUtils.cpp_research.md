# Research: sources/llvm-project/llvm/lib/Transforms/Utils/CtorUtils.cpp

Source group: `group-006688-74210b2df8a4`
Grouped report: `Docs/researches/groups/group-006688-74210b2df8a4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/CtorUtils.cpp`
- Purpose: utilities for reading and pruning `llvm.global_ctors`.
- Important symbols: `optimizeGlobalCtorsList`, `findGlobalCtors`, `parseGlobalCtors`, `removeGlobalCtors`.
- Key behavior: only handles a narrow, safe shape of `llvm.global_ctors`: unique initializer, array form, function pointer entries with zero-arg functions or nulls. Entries are examined in stable priority order before removal.
- Dependencies: works at `Module`/`GlobalVariable`/`ConstantArray` level only; no analyses required.
- Integration role: helper for passes that can fold/remove global constructors after proving a constructor is unnecessary or evaluable.
- Risks: deliberately bails on complex ctor shapes, non-unique initializers, or non-zero-arg functions. Removal may replace the entire global variable if array size changes, so users must tolerate GV replacement.
- Study notes: the callback contract in `optimizeGlobalCtorsList` is the extension point; everything else is validation/parsing/rebuild logic.
