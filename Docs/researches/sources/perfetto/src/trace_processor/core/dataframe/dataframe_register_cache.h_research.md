# Research: sources/perfetto/src/trace_processor/core/dataframe/dataframe_register_cache.h

Source group: `group-007498-8d5fdbc15b96`
Grouped report: `Docs/researches/groups/group-007498-8d5fdbc15b96_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/dataframe_register_cache.h`
- Purpose: caches bytecode register allocations keyed by register-kind plus pointer identity.
- Important symbols: `DataframeRegisterCache`, `CachedRegister<T>`, and internal `CacheKey { reg_type, ptr }` with `PerfettoHashValue`.
- Dependencies: `interpreter::BytecodeBuilder`, typed register handles, `FlatHashMapV2`, Murmur hashing.
- Integration role: used by query planning to reuse the same register for repeated references to the same column storage, null bitvector, specialized storage, or index permutation.
- Risks: cache identity is raw-pointer-based, so it assumes stable object addresses during plan building and that `(reg_type, ptr)` uniquely distinguishes register semantics; misuse across mutated/rebound objects could alias wrong register initializations.
- Study notes: the explicit `reg_type` discriminator prevents collisions when the same column pointer is used for different logical register views.
