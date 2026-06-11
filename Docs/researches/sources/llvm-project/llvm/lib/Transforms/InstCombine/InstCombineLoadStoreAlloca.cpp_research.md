# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineLoadStoreAlloca.cpp

Source group: `group-006658-e2e85f75c0b9`
Grouped report: `Docs/researches/groups/group-006658-e2e85f75c0b9_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineLoadStoreAlloca.cpp`
- Purpose: implements InstCombine transforms for `alloca`, `load`, and `store`, plus local helpers for pointer/user rewriting, aggregate load/store unpacking, trivial DSE/CSE, and null/undef memory simplifications.
- Important symbols:
  - `isOnlyCopiedFromConstantMemory(...)` proves an `alloca` is populated exactly once from immutable memory and otherwise only read, enabling replacement with the source object.
  - `PointerReplacer` handles the hard case where source and alloca pointers differ in address space; it traces load/phi/select/GEP/memtransfer/addrspacecast users and rebuilds a compatible use graph.
  - `simplifyAllocaArraySize` canonicalizes alloca array size/type shape, including scalar canonicalization and `[C x Ty], 1` rewriting.
  - `combineLoadToNewType` / `combineStoreToNewValue` retarget load/store types while preserving atomic/volatile constraints and metadata.
  - `unpackLoadToAggregate` / `unpackStoreToAggregate` scalarize padding-free aggregate memory accesses.
- Configuration and stats:
  - `MaxCopiedFromConstantUsers` caps use-graph exploration for the “copy from constant” alloca optimization.
  - `NumDeadStore`, `NumGlobalCopies` track dead-store elimination and alloca-to-global replacement.
  - Uses external `ProfcheckDisableMetadataFixes` when building selects during rewrites.
- Dependencies: relies on AA (`AAResults`, `BatchAAResults`), `Loads.h` (`FindAvailableLoadedValue`), `DataLayout`, `ValueTracking` helpers like dereferenceability/alignment checks, lifetime intrinsics, and InstCombine insertion/replacement utilities.
- Integration role:
  - `visitAllocaInst` canonicalizes size, coalesces zero-sized allocas, replaces read-only copied allocas with constant memory, then falls back to generic allocation-site cleanup.
  - `visitLoadInst` chains simplification, type canonicalization, GEP-index-to-zero folding, aggregate unpacking, CSE/forwarding, null/undef-to-unreachable, address-select-to-value-select rewriting, non-null propagation, and protected-field/ptrauth handling.
  - `visitStoreInst` mirrors this for type canonicalization, aggregate unpacking, trivial dead-store cleanup, null/undef handling, non-null propagation, and ptrauth store rewriting.
  - `mergeStoreIntoSuccessor` is CFG-sensitive store sinking/merging for triangle/if-else patterns.
- Risks:
  - Many transforms are explicitly limited to `isSimple()` / `isUnordered()` to avoid volatile/ordered atomic semantic changes.
  - Aggregate unpacking refuses padded structs and large arrays to avoid semantic loss and compile-time blowups.
  - `PointerReplacer` mutates PHI types/incoming values in place and only accepts a narrow set of user shapes; unsupported users abort the optimization.
  - Null/undef store/load folds intentionally create unreachable markers, so they are semantically aggressive and depend on LLVM’s UB model.
- Study notes: the most interesting paths are the alloca-from-constant replacement and the load/store type canonicalization machinery; both show InstCombine’s pattern of “preserve semantics exactly, but expose IR shapes that later passes optimize better.”
