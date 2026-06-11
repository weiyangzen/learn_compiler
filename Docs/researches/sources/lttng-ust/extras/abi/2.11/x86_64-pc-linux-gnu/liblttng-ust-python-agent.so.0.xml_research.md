# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.0.xml

Source group: `group-007357-48478fd819df`
Grouped report: `Docs/researches/groups/group-007357-48478fd819df_research.md`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.0.xml`

Purpose: ABI snapshot for the Python tracing agent built from `liblttng-ust-python-agent/lttng_ust_python.c`. Its public surface is very small: one function, `py_tracepoint`, plus one tracepoint object and one provider-ref object.

Important symbols/configuration: `py_tracepoint(const char *asctime, const char *msg, const char *logger_name, const char *funcName, unsigned int lineno, unsigned int int_loglevel, unsigned int thread, const char *threadName)` is the only exported function. Exported variables are `__tracepoint_lttng_python___event` and `__tracepoint_provider_lttng_python`, both declared from `lttng_ust_python.h`. The tracepoint carrier types are the same shared `lttng_ust_tracepoint` / `tracepoint_dlopen` / destructor-symbol structs seen elsewhere.

Dependencies: depends on `liblttng-ust.so.0` and `liblttng-ust-tracepoint.so.0` plus the same runtime stack as other UST components: `libpthread`, `libc`, `librt`, `libdl`, `libnuma`, `liburcu-bp`, and `liburcu-cds`.

Integration role: this library appears to adapt Python logging/runtime metadata into a single LTTng UST event stream named `lttng_python:event`. The function signature shows the event payload shape directly: timestamp string, message, logger/function names, line number, log level, thread id, and thread name.

Risks: the ABI is string-heavy and exposes ownership/lifetime ambiguity for all `const char *` inputs; callers must ensure pointers remain valid during event emission. `unsigned int thread` and `unsigned int lineno` hard-code width assumptions into the exported boundary. Only one event tracepoint is visible, so schema evolution pressure concentrates on this single payload.

Study notes: compare this file with the pthread wrapper and tracepoint runtime to see the common provider/tracepoint registration model. The most useful source anchors are `lttng_ust_python.c` line 27 and `lttng_ust_python.h` line 27.
