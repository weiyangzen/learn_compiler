# Research: sources/lttng-ust/tests/compile/api1/hello.cxx/hello.cpp

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api1/hello.cxx/hello.cpp`
Purpose: C++ API1 sample emitting a rich payload and signal-handler event. Important symbols: `LTTNG_UST_TRACEPOINT_DEFINE`, `tracepoint(...)` callsites, `inthandler`; deps: provider header and libc/system headers. Integration role: similar payload coverage to API0 C++ sample, while also validating compat alias availability unless strict mode is used; risk/study note: although under `api1`, this file still calls `tracepoint`, so the compat-disabled target is what really tests alias removal.
