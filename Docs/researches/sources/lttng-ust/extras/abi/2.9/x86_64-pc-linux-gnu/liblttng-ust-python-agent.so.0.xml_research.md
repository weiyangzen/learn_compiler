# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.0.xml

Source group: `group-007367-1db6873f12d3`
Grouped report: `Docs/researches/groups/group-007367-1db6873f12d3_research.md`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.0.xml`

- Purpose: ABI snapshot for `liblttng-ust-python-agent.so.0`, a very small bridge library exposing one C entrypoint, `py_tracepoint`, to emit a Python-related LTTng event.
- Important symbols/configuration: exported function surface is only `py_tracepoint`. Exported tracepoint state is `__tracepoint_lttng_python___event` plus provider ref `__tracepoint_provider_lttng_python`; `__tracepoints__disable_destructors` is again weak. This strongly suggests a single provider/single event ABI surface for the agent.
- Dependencies: depends on `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `librt`, `libdl`, `liburcu-bp`, `liburcu-cds`, `libpthread`, and `libc`. The agent is layered directly on the same tracepoint runtime as the pthread wrapper.
- Integration role: `py_tracepoint` lives in `liblttng-ust-python-agent/lttng_ust_python.c` and publishes through tracepoint metadata declared in `lttng_ust_python.h`. The arguments expose the shape of the producer side: `asctime`, `msg`, `logger_name`, `funcName`, `lineno`, `int_loglevel`, `thread`, and `threadName`.
- ABI-relevant types: the manifest reuses the same `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_dlopen` layouts as the other LTTng components. `py_tracepoint` itself is an all-C ABI using `const char *` and `unsigned int`, which keeps the boundary simple for a higher-level language binding.
- Risks: the ABI exposes raw string pointers and integer fields only; ownership, lifetime, and encoding are not described here, so callers must match the implementation’s expectations exactly. `unsigned int` for `lineno`, `int_loglevel`, and `thread` is architecture-stable on this target, but any binding that assumes wider native Python integer storage still needs explicit marshaling.
- Study notes: this is a minimal exported surface compared with the core tracepoint library, so most compatibility weight here is in the event schema implied by the `py_tracepoint` parameter list rather than in many callable APIs.
