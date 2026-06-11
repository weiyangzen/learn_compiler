# Research: sources/systemtap/testsuite/systemtap.unprivileged/loop.c

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.unprivileged/loop.c`
Purpose: main executable for unprivileged tracing tests, combining inline calls, threaded execution, and SDT probes in a perpetual loop unless an argument is passed. Important symbols are thread entry `bar`, inline `ibar`, non-inline `tbar`, probe `STAP_PROBE(_test_, main_enter)`, and optional `NOSLEEP`.  
Dependencies/integration: links against `libloopfunc`, uses pthreads, and includes comments explaining DWARF call-site expectations for `.callee("tbar")` tests. Risks/study notes: this is explicitly crafted for debug-info/probe-behavior testing, not application logic.
