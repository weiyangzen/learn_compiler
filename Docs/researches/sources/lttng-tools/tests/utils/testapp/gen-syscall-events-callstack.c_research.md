# Research: sources/lttng-tools/tests/utils/testapp/gen-syscall-events-callstack.c

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-syscall-events-callstack.c`
Purpose: generate a predictable userspace call chain ending in a raw `gettid` syscall, for callstack-context tests.

Important symbols/configuration: `nooptimization` attribute prevents inlining/optimization; raw assembly implementations of `my_gettid()` for `x86_64` and `i386`; function chain `fct_a -> fct_b -> fct_c -> my_gettid`; waits on a start file before running.

Dependencies/integration: depends on `utils.h` and architecture-specific syscall ABI details. `Makefile.am` disables PIE and omits frame-pointer omission for this binary to stabilize stack resolution.

Risks: architecture support is intentionally narrow; stack-shape assumptions are fragile under toolchain changes; global `volatile int val` is used to inhibit optimization but still depends on compiler behavior.

Study notes: this file pairs directly with `parse-callstack.py`; together they create a controlled symbol-resolution test.
