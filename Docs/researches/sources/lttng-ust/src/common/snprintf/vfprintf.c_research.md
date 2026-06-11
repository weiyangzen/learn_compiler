# Research: sources/lttng-ust/src/common/snprintf/vfprintf.c

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/snprintf/vfprintf.c`
- Purpose: full custom `vfprintf` engine with integer/string formatting, positional arguments, width/precision parsing, buffered output, and optional but currently disabled float support.
- Important symbols: `ust_safe_vfprintf`, `__find_arguments`, `__grow_type_table`, formatting macros (`PRINT`, `PAD`, `GETARG`, etc.), and the local `union arg`.
- Dependencies/configuration: consumes almost every header in `snprintf/`; uses `mmap` for dynamic arg/type tables to avoid malloc reliance; float helpers are gated by `FLOATING_POINT`.
- Integration role: core implementation behind `ust_safe_snprintf`, likely used in logging/debug/error formatting across UST internals.
- Risks: large parser with many state flags; positional-argument handling is intricate and ABI-sensitive; overflow paths translate to `ENOMEM`; the visible `TP_MAXINT` case stores into `intmaxarg`, which is worth double-checking if `%n` with maxint types is exercised.
- Study notes: read in two passes: first format parsing/output flow, then positional-argument pre-scan/build. The comments explain why mmap is preferred over malloc/alloca here.
