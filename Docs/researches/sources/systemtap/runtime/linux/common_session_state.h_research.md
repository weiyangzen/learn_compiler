# Research: sources/systemtap/runtime/linux/common_session_state.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/common_session_state.h`
Purpose: defines translator-emitted global/session state accessors and init/exit helpers. Key symbols/deps: `DEFINE_SESSION_ATOMIC`, atomic counters like `session_state()`, `error_count()`, `skipped_count()`, optional `STP_ALIBI`/`STP_TIMING` arrays, `stp_session_init()`/`stp_session_exit()`, and optional `kallsyms_lookup_name("udelay_simple")` resolution. Integration/risk/study: central runtime session bookkeeping; risks are bounds assumptions on `STP_PROBE_COUNT`, NULL-returning stat allocators, and conditional dependence on autoconf macros around `udelay_simple`.
