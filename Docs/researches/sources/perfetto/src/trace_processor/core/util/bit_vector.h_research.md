# Research: sources/perfetto/src/trace_processor/core/util/bit_vector.h

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/util/bit_vector.h`
Purpose: compact, performance-oriented bitset implementation for trace-processor workloads. It supports creation with preset size/value, append and bulk append, bit mutation/query, per-word popcount helpers, `PackLeft` filtering of `uint32_t` sequences, prefix-popcount generation, cloning, in-place compaction via PEXT-like extraction, resize/shrink/clear operations, and internal word-level packing. Important implementation details include `FlexVector<uint64_t>` backing storage, x64 `_pext_u64` acceleration when enabled, and `CompactInPlace`’s bit packing across word boundaries.

Dependencies: build-config/compiler macros, logging, bit helpers, `FlexVector`, and `Slab`. Integration role: used pervasively for null tracking, dense membership tests, prefix-popcount caches for sparse-null translation, and filtering. Risks: API is intentionally low-level and relies on size/alignment invariants; many methods are unchecked except debug assertions, and `PackLeft` assumes source values are valid bit indices. Study notes: `Compact` is a notable advanced primitive that reuses the source storage buffer, which matters for performance and move-only semantics.
