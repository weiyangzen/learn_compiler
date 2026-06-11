# Research: sources/llvm-project/llvm/unittests/CAS/BuiltinUnifiedCASDatabasesTest.cpp

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CAS/BuiltinUnifiedCASDatabasesTest.cpp`
- Purpose: checks a subtle persistence contract in unified on-disk CAS databases: a materialization check should pin data against garbage collection.
- Important symbols: `createOnDiskUnifiedCASDatabases`, `ObjectStore::setSizeLimit`, `isMaterialized`, `pruneStorageData`.
- Dependencies: on-disk CAS support via `OnDiskCASTest`, action cache/object store APIs.
- Integration role: protects GC behavior when clients query object materialization before pruning.
- Risks: single-object scenario only; does not explore multiple references or cache interactions.
- Study notes: the test repeatedly reopens the databases to ensure the protection survives process/database lifecycle boundaries.
