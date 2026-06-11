# Research: sources/llvm-project/llvm/unittests/CAS/UnifiedOnDiskCacheTest.cpp

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CAS/UnifiedOnDiskCacheTest.cpp`
- Purpose: end-to-end test of `UnifiedOnDiskCache` combining graph DB, key-value DB, validation, size-limit tracking, and garbage collection.
- Important symbols: `UnifiedOnDiskCache::open`, `getGraphDB`, `getKeyValueDB`, `validateIfNeeded`, `hasExceededSizeLimit`, `needsGarbageCollection`, `collectGarbage`.
- Dependencies: custom-hasher parameterized fixture, `OnDiskCommonUtils`, recursive file-size counter `countFileSizes`.
- Integration role: highest-level persistence/GC regression suite for unified CAS storage.
- Risks: GC expectations are scenario-specific: some objects/keys survive because they remain roots, others are intentionally collected. Changing root policy would affect many assertions.
- Study notes: this test is a good map of retention semantics: root graph objects and cache entries can keep data alive across GC cycles.
