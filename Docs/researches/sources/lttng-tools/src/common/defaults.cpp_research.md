# Research: sources/lttng-tools/src/common/defaults.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/defaults.cpp`
- Purpose: runtime-backed default helpers for channel subbuffer sizes and process-wide default `pthread_attr_t`.
- Important symbols: `default_get_*_subbuf_size()` all clamp compile-time defaults against runtime page size; constructor `init_default_pthread_attr()` computes stack size from `getrlimit(RLIMIT_STACK)` and `pthread_attr_getstacksize()`.
- Dependencies/integration/risks: depends on compile-time constants from `defaults.hpp`, logging macros, pthreads, and constructor/destructor attributes; constructor ordering matters and comments explicitly warn these helpers are unsafe from other constructors; stack-size logic may silently cap to hard limit after warning.
