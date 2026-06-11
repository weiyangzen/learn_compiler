# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.0.xml

Source group: `group-007360-6ac1a321c039`
Grouped report: `Docs/researches/groups/group-007360-6ac1a321c039_research.md`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.0.xml`

This ABI corpus describes a small Python-facing agent library whose visible job is to publish Python event data into a single LTTng provider/event pair. The exported callable surface is only `py_tracepoint`.

Important visible symbols/configuration:
- Soname is `liblttng-ust-python-agent.so.0`; source path is `lttng_ust_python.c` under `liblttng-ust-python-agent`.
- `py_tracepoint` takes eight parameters: `asctime`, `msg`, `logger_name`, `funcName`, `lineno`, `int_loglevel`, `thread`, and `threadName`.
- It exports one tracepoint object, `__tracepoint_lttng_python___event`, and one provider ref, `__tracepoint_provider_lttng_python`.
- It uses the same shared LTTng tracepoint runtime structs (`lttng_ust_tracepoint*`, dlopen/destructor symbol tables) as other UST components.

Dependencies and integration role:
- Depends on `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `libpthread`, `liburcu-*`, `libnuma`, `libdl`, `librt`, and `libc`.
- No Python runtime library dependency is visible in this ABI file; from the visible surface alone, this looks like a C bridge that other Python-side code can call into.

Risks and study notes:
- The event schema is effectively encoded in the `py_tracepoint` signature; changing parameter order/types would be an ABI break.
- All text inputs are raw `const char *`; ownership, encoding, and nullability rules are not visible here, so callers must match the implementation contract in source.
- `lineno`, `int_loglevel`, and `thread` are all `unsigned int`, which is simple but constrains width and may matter for cross-language bindings.
