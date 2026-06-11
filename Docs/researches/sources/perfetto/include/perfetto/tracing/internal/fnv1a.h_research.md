# Research: sources/perfetto/include/perfetto/tracing/internal/fnv1a.h

Source group: `group-007466-c6b128985337`
Grouped report: `Docs/researches/groups/group-007466-c6b128985337_research.md`

## `sources/perfetto/include/perfetto/tracing/internal/fnv1a.h`
- Purpose: constexpr 64-bit FNV-1a hashing helpers.
- Important symbols: `kFnv1a64OffsetBasis`, `kFnv1a64Prime`, overloads `Fnv1a(const char*)` and `Fnv1a(const void*, size_t)`.
- Dependencies/integration: general internal utility; the header itself shows no direct consumers.
- Risks/study notes: explicitly non-cryptographic. Being `constexpr` makes it suitable for compile-time hashing of literals.
