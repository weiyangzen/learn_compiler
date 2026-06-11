# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-dl.so.0.xml

Source group: `group-007352-7344fbe8e13a`
Grouped report: `Docs/researches/groups/group-007352-7344fbe8e13a_research.md`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-dl.so.0.xml`
- Purpose: ABI description for `liblttng-ust-dl.so.0`, a dynamic-loader interposition library built from `liblttng-ust-dl/lttng-ust-dl.c`, with tracepoint declarations additionally attributed to `ust_dl.c`.
- Important symbols: exports interposed `dlopen(const char*, int)`, `dlmopen(Lmid_t, const char*, int)`, and `dlclose(void*)`. It also exports tracepoint objects for `dlopen`, `dlmopen`, `build_id`, `debug_link`, and `dlclose`, plus provider ref `__tracepoint_provider_lttng_ust_dl` and weak `__tracepoints__disable_destructors`.
- Configuration/data model: records the shared LTTng tracepoint structs plus `Lmid_t` from `/usr/include/dlfcn.h`. Function signatures show this library’s ABI depends directly on glibc loader types and exact interposer signatures.
- Dependencies/integration: linked to the same LTTng/URCU/glibc stack as the profiling libraries, including `libdl`. Integration role is explicit from symbol set: it sits on the loader path and emits LTTng tracepoints around loader operations and associated metadata (`build_id`, `debug_link`).
- Risks/study notes: interposer ABI is sensitive to exact libc signatures and symbol resolution order. Any mismatch in `dlopen`/`dlmopen`/`dlclose` prototypes, or changes to tracepoint object names in `ust_dl.h`, would break compatibility; the extra `abi-instr` block for `ust_dl.c` shows the provider symbol is part of the published ABI too.
