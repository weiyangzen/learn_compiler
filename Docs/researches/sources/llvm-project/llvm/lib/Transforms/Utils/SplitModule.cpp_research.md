# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SplitModule.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SplitModule.cpp`
Purpose: splits one LLVM `Module` into `N` linkable partitions for parallel/LTO-oriented code generation.

Important symbols/configuration:
- `ClusterMapType`, `ComdatMembersType`, `ClusterIDMapType` track partitioning constraints.
- `addNonConstUser` and `addAllGlobalValueUsers` recursively union globals/functions that must stay together because of uses through instructions, globals, and constant-expression chains.
- `getGVPartitioningRoot` keeps aliases with aliasees and ifuncs with resolvers.
- `findPartitions` builds equivalence classes for locals/comdats/blockaddresses, then greedily balances clusters across `N` partitions using `BalancingQueueType`.
- `externalize` upgrades local linkage to hidden external linkage when `PreserveLocals` is false.
- `isInPartition` hashes symbol/comdat names with low 16 bits of MD5 for deterministic fallback partitioning.
- `SplitModule(...)` orchestrates optional externalization, local-preserving clustering, optional round-robin assignment of unmapped external functions, then `CloneModule` per partition.

Dependencies:
- IR graph types: `Function`, `GlobalVariable`, `GlobalAlias`, `GlobalIFunc`, `Comdat`, `BlockAddress`.
- Cloning/mapping infrastructure: `CloneModule`, `ValueToValueMapTy`.
- Deterministic hashing via `llvm::MD5`.

Integration role:
- Core utility for partitioned codegen where each cloned module contains selected definitions and declarations for the rest.

Risks:
- Determinism depends on name stabilization; unnamed entities are forcibly renamed to `"__llvmsplit_unnamed"`.
- Only locals/comdat/alias-ifunc relationships explicitly force clustering here; anything not captured falls back to hash/round-robin assignment.
- Clones all `N` partitions; comment notes the original module is not reused even for the last partition.

Study notes:
- Follow `recordGVSet` inside `findPartitions`; it encodes the “must stay together” rules.
- Distinguish two strategies: exact cluster preservation via `ClusterIDMap`, then name-hash fallback for everything else.
