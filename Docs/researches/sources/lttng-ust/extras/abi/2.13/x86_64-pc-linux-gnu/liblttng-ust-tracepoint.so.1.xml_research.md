# Research: sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-tracepoint.so.1.xml

Source group: `group-007364-5271fcc8227c`
Grouped report: `Docs/researches/groups/group-007364-5271fcc8227c_research.md`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-tracepoint.so.1.xml`
- Purpose: ABI snapshot for the tracepoint runtime library that manages provider registration, module registration, probe lifecycle, and exported RCU/destructor helper hooks.
- Important symbols/config: the main API surface is `lttng_ust_tracepoint_provider_register/unregister`, `lttng_ust_tracepoint_module_register/unregister`, `tracepoint_register_lib`, `lttng_ust_tp_probe_register_queue_release`, `..._unregister_queue_release`, `..._prune_release_queue`, and the runtime hooks `lttng_ust_tp_init/exit`, `lttng_ust_tp_rcu_read_lock/unlock`, `lttng_ust_tp_rcu_dereference_sym`, `lttng_ust_tp_disable_destructors`, `lttng_ust_tp_get_destructors_state`.
- Dependencies: depends on `liblttng-ust-common.so.1`, `libdl`, `libnuma`, `libpthread`, and `libc`. The public type surface is mostly `tracepoint.h` / `tracepoint-types.h` structs and strings/function-pointer signatures for provider/event/probe lookup.
- Integration role: this is the coordination layer shared by instrumented providers and higher-level UST libraries. Other libraries in the manifest reference its exported module-registration function pointers and destructor/RCU helpers through `lttng_ust_tracepoint_dlopen` and `lttng_ust_tracepoint_destructors_syms`.
- Risks: this ABI is highly central; breakage in symbol names or function-pointer signatures would cascade into every provider library. The queue-release APIs indicate deferred probe teardown, so correctness depends on subtle lifecycle/RCU behavior not visible here. The extra `logging.c` ABI block also means logging globals are part of the exported data contract.
- Study notes: line numbers show the file is large and feature-dense (`tracepoint.c` exports span roughly lines `635` to `1087`). Read this library first to understand provider/module registration semantics before studying higher-level `liblttng-ust.so.1`.
