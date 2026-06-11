# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.0.xml

Source group: `group-007354-5856156d30de`
Grouped report: `Docs/researches/groups/group-007354-5856156d30de_research.md`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.0.xml`
This ABI corpus captures `liblttng-ust-python-agent.so.0`, built from `liblttng-ust-python-agent/lttng_ust_python.c`. The visible role is a Python-facing bridge that exposes one public function, `py_tracepoint`, and one provider/event pair for emitting LTTng events from Python logging data.

The key exported function is `py_tracepoint(const char *asctime, const char *msg, const char *logger_name, const char *funcName, unsigned int lineno, unsigned int int_loglevel, unsigned int thread, const char *threadName)`. The parameter list is the most important ABI detail here: the agent passes formatted strings plus numeric log metadata directly into the tracing layer. Exported variables are limited to `__tracepoint_lttng_python___event`, `__tracepoint_provider_lttng_python`, and weak `__tracepoints__disable_destructors`. As in the pthread wrapper, the XML includes shared LTTng runtime structs `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_dlopen`.

Dependencies are lighter than the pthread wrapper: `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `librt.so.1`, `libdl.so.2`, and libc/loader. Integration role is straightforward: this shared object contributes a single tracepoint provider (`lttng_python`) to the broader LTTng UST runtime and is likely meant to be called by a Python extension or agent layer rather than by generic C consumers. Risks are mostly contract rigidity and data-shape expectations: the ABI fixes all string inputs as `const char *` and several fields as `unsigned int`, so width or encoding mismatches at higher layers would not be caught here. Study notes: focus on `lttng_ust_python.c` line `27` for the only function entry point and `lttng_ust_python.h` line `27` for the provider/event declaration.
