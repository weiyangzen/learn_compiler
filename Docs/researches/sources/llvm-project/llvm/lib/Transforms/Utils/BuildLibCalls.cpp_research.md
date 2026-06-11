# Research: sources/llvm-project/llvm/lib/Transforms/Utils/BuildLibCalls.cpp

Source group: `group-006687-57c3fc2f22c2`
Grouped report: `Docs/researches/groups/group-006687-57c3fc2f22c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/BuildLibCalls.cpp`
- Purpose: central utility for describing, creating, and annotating libcalls in LLVM IR. It both infers function attributes for known `LibFunc`s and emits canonical `CallInst`s for string/memory/math/allocator/runtime helper calls.
- Important symbols: `inferNonMandatoryLibFuncAttrs`, `getOrInsertLibFunc`, `isLibFuncEmittable`, `emitLibCall`, many `emit*` helpers (`emitStrLen`, `emitMalloc`, `emitUnaryFloatFnCall`, etc.). The file also defines many attribute setters (`setOnlyReadsMemory`, `setRetDoesNotAlias`, `setAllocKind`, `setWillReturn`, etc.) and `STATISTIC`s for inferred attributes.
- Dependencies/configuration: heavily depends on `TargetLibraryInfo` for libfunc availability, naming, ABI extension attributes, `size_t`/`int` widths, and float-function mapping; uses `MemoryEffects`, `DataLayout`, `IRBuilderBase`, and `MemoryBuiltins` helpers (`isLibFreeFunction`, `isReallocLikeFn`).
- Integration role: shared lowering/optimization infrastructure. Passes can emit libcalls without hardcoding symbol names/types/ABI quirks, and can enrich existing declarations with aliasing/memory/noreturn/nocallback/alloc-family metadata that later analyses and transforms consume.
- Risks: the giant `switch (TheLibFunc)` is correctness-sensitive. Overstating memory behavior, capture behavior, or `nofree`/`willreturn` on a target-specific libc implementation can miscompile. There are also ABI-sensitive details around i32 extension attributes and register-parameter marking.
- Study notes: pay attention to the distinction between mandatory signature shaping in `getOrInsertLibFunc` and non-mandatory semantic inference in `inferNonMandatoryLibFuncAttrs`. The post-switch `setDoesNotFreeMemory` step intentionally waits until alloc/free/realloc classification is known.
