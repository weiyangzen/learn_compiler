# Research: sources/perfetto/buildtools/libbacktrace_config/backtrace-supported.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/buildtools/libbacktrace_config/backtrace-supported.h`
Build-time capability header for libbacktrace in Perfetto’s standalone build. It hard-codes `BACKTRACE_SUPPORTED=1`, disables malloc use with `BACKTRACE_USES_MALLOC=0`, and enables threads/data support; downstream backtrace sources use these macros to select code paths. Main risk is configuration drift if the embedded libbacktrace assumptions stop matching supported targets.
