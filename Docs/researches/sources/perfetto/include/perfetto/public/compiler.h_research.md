# Research: sources/perfetto/include/perfetto/public/compiler.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/compiler.h`
- Purpose: compiler-compatibility macro layer shared by public headers.
- Key symbols: branch prediction (`PERFETTO_LIKELY`, `PERFETTO_UNLIKELY`), C/C++ cast helpers, `PERFETTO_NULL`, inline/no-inline macros, `PERFETTO_HAS_BUILTIN`.
- Dependencies/integration: foundational header for both ABI and convenience layers.
- Risks/study notes: `PERFETTO_ALWAYS_INLINE` is intentionally disabled on GCC due to false-positive failures; macros are chosen to keep headers dual-language compatible.
