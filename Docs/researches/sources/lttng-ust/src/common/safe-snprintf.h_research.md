# Research: sources/lttng-ust/src/common/safe-snprintf.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/safe-snprintf.h`
- Purpose: small internal API for the custom safe snprintf implementation.
- Important symbols: `ust_safe_vsnprintf`, `ust_safe_snprintf`.
- Dependencies/configuration: printf-format attribute is preserved on `ust_safe_snprintf`.
- Integration role: front-ends internal formatting needs without depending on libc stdio internals or potentially unsafe global FILE state.
- Risks: only declares the API; behavior details live in the vendored snprintf implementation.
- Study notes: this is a thin facade over the `common/snprintf/` subtree.
