# Research: sources/llvm-project/llvm/unittests/CAS/OnDiskCommonUtils.h

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CAS/OnDiskCommonUtils.h`
- Purpose: header-only helper library for on-disk CAS tests.
- Important symbols: aliases `HasherT`, `HashType`, `ValueType`; digest helpers for strings/files; `store`, `cachePut`, `cacheGet`, `printTree`; declarations for temp-file creators.
- Dependencies: on-disk CAS DB classes, `BuiltinObjectHasher`, BLAKE3, testing error helpers.
- Integration role: small convenience layer that turns low-level graph/key-value APIs into deterministic testing operations.
- Risks: helpers often use `EXPECT_THAT_ERROR`, so they embed test assertions inside utility code; convenient but less reusable outside GTest.
- Study notes: `printTree` is the recursive tree visualizer many on-disk graph tests compare against.
