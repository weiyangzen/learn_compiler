# Research: sources/lttng-ust/tests/compile/api0/hello.cxx/hello.cpp

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api0/hello.cxx/hello.cpp`
Purpose: C++ sample emitting a rich event payload and a signal-handler tracepoint. Important symbols: `TRACEPOINT_DEFINE`, `inthandler`, `tracepoint(ust_tests_hello, tptest, ...)`, enum argument `15`; deps: sockets/network byte order, signal API, provider header. Integration role: compile/run example covering arrays, sequences, strings, floats, enums, and signal-handler emission under API0 C++; risk/study note: signal-handler tracing is intentional test coverage, but async-signal-safety is not analyzed here.
