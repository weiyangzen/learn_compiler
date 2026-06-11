# Research: sources/llvm-project/llvm/unittests/CAS/OnDiskGraphDBTest.cpp

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CAS/OnDiskGraphDBTest.cpp`
- Purpose: heavy coverage of `OnDiskGraphDB` storage, lookup, validation, upstream fault-in policies, file-backed objects, and storage accounting.
- Important symbols: `OnDiskGraphDB::open`, `FaultInPolicy::{SingleNode,FullTree}`, `store`, `digest`, `load`, `containsObject`, `getStorageSize`, `getInternalFileBackedObjectData`.
- Dependencies: `CASTestConfig`, `OnDiskCommonUtils`, memory buffers, optional `EXPENSIVE_CHECKS`.
- Integration role: core regression suite for the persistent graph database that underpins on-disk CAS.
- Risks: many tests depend on deterministic hashing and exact fault-in policy persistence. Some scenarios are configuration-gated and may not run everywhere.
- Study notes: the fault-in tests clearly show the difference between copying only the requested node versus recursively importing an entire reachable tree.
