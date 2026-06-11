# Research: sources/mold/third-party/zstd/lib/deprecated/zbuff_common.c

Source group: `group-007440-7f9be2283ffe`
Grouped report: `Docs/researches/groups/group-007440-7f9be2283ffe_research.md`

## `sources/mold/third-party/zstd/lib/deprecated/zbuff_common.c`
- Purpose: deprecated error-wrapper implementation for `ZBUFF_*`.
- Important symbols: `ZBUFF_isError()` forwards to `ERR_isError()`, and `ZBUFF_getErrorName()` forwards to `ERR_getErrorName()`.
- Dependencies/integration: depends on internal error helpers and the deprecated `zbuff.h` declarations. This is a thin compatibility shim, not a distinct subsystem.
- Risks: essentially none in algorithmic terms; its only role is preserving old symbol names and error-reporting behavior.
- Study notes: confirms that deprecated buffered API error semantics are identical to the core zstd error system.
