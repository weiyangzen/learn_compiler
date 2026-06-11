# Research: sources/lttng-ust/src/common/snprintf/snprintf.c

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/snprintf/snprintf.c`
- Purpose: top-level snprintf wrappers building a temporary string-backed `LTTNG_UST_LFILE` and delegating to `ust_safe_vfprintf`.
- Important symbols: `ust_safe_vsnprintf`, `ust_safe_snprintf`, `DUMMY_LEN`.
- Dependencies/configuration: depends on `local.h`, `safe-snprintf.h`, and the FILE-extension setup macros.
- Integration role: main user-facing entry point for the internal formatter API.
- Risks: clamps `size_t n` down to `INT_MAX` because internals use `int`; zero-length buffers are replaced by a dummy byte to avoid stdio edge cases.
- Study notes: the wrapper always NUL-terminates the buffer it actually uses, matching expected snprintf behavior.
