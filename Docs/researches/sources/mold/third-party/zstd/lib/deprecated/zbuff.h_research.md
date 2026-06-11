# Research: sources/mold/third-party/zstd/lib/deprecated/zbuff.h

Source group: `group-007440-7f9be2283ffe`
Grouped report: `Docs/researches/groups/group-007440-7f9be2283ffe_research.md`

## `sources/mold/third-party/zstd/lib/deprecated/zbuff.h`
- Purpose: deprecated buffered streaming API compatibility header. It remaps old `ZBUFF_*` names onto `ZSTD_CStream`/`ZSTD_DStream` and documents legacy calling conventions.
- Important symbols/configuration: `ZBUFF_DEPRECATED(...)` expands to compiler-specific deprecation attributes unless `ZBUFF_DISABLE_DEPRECATE_WARNINGS` is set. Typedefs `ZBUFF_CCtx` and `ZBUFF_DCtx` alias current stream context types. Declares deprecated init/continue/flush/end/recommended-size/error helpers.
- Integration role: pure compatibility surface for older callers; actual behavior is implemented by thin wrappers in `zbuff_common.c`, `zbuff_compress.c`, and `zbuff_decompress.c`, which forward into current `ZSTD_*` APIs.
- Risks: public comments warn this API is deprecated and should migrate to `zstd.h`. The `ZBUFF_STATIC_LINKING_ONLY` section exposes experimental/static-only advanced constructors and init helpers; using them with dynamic linkage is explicitly discouraged.
- Study notes: useful for identifying legacy ABI commitments. The header is mostly documentation plus symbol aliases; no algorithmic logic lives here.
