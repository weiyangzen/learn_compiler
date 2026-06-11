# Research: sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.1.xml

Source group: `group-007364-5271fcc8227c`
Grouped report: `Docs/researches/groups/group-007364-5271fcc8227c_research.md`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-python-agent.so.1.xml`
- Purpose: ABI snapshot for the Python logging agent library; it exports a single tracing entrypoint, `py_tracepoint`.
- Important symbols/config: `py_tracepoint(const char*, const char*, const char*, const char*, unsigned int, unsigned int, unsigned int, const char*)` carries Python log-event payload fields such as timestamp string, message, logger name, function name, line number, log level, thread id, and thread name. The provider globals are `lttng_ust_tracepoint_lttng_python___event`, `lttng_ust__probe_desc___lttng_python`, and `lttng_ust_tracepoint_provider_lttng_python`.
- Dependencies: depends on `liblttng-ust.so.1`, `liblttng-ust-tracepoint.so.1`, `liblttng-ust-common.so.1`, plus libc/runtime libs. No Python C-API symbols are visible in this ABI view; the interface exposed here is plain C strings/integers.
- Integration role: this is a thin agent-facing adapter that packages Python-side logging data into one UST tracepoint provider/event. The shared tracepoint registration machinery is visible again through `lttng_ust_tracepoint_dlopen` and `lttng_ust_tracepoint_destructors_syms`.
- Risks: only one exported function means callers are tightly coupled to its exact parameter order and string lifetime assumptions. The use of `unsigned int` for line number, log level, and thread id is stable at the ABI level but may constrain higher-level integrations if upstream languages use wider types.
- Study notes: compared with the pthread wrapper, this library is much narrower: one provider, one event, one exported function. It is a good minimal example of how an agent-specific payload is surfaced into the general LTTng UST event model.
