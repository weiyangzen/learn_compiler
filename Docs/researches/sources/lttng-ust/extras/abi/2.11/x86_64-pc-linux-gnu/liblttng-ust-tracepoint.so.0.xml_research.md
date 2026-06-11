# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-tracepoint.so.0.xml

Source group: `group-007357-48478fd819df`
Grouped report: `Docs/researches/groups/group-007357-48478fd819df_research.md`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-tracepoint.so.0.xml`

Purpose: ABI snapshot for the shared tracepoint runtime itself, primarily from `liblttng-ust/tracepoint.c`, with additional signal-safe formatting/output support compiled from the `snprintf/` subtree. This is the core registration, update, destructor-control, and safe logging library used by higher-level agent/wrapper libraries.

Important symbols/configuration: the main exported control surface is `__tracepoint_probe_register`, `__tracepoint_probe_unregister`, queue-release variants, `tracepoint_probe_register_noupdate`, `tracepoint_probe_unregister_noupdate`, `tracepoint_probe_update_all`, `tracepoint_register_lib`, `tracepoint_unregister_lib`, and `tracepoint_set_new_tracepoint_cb`. Lifecycle/control exports include `init_tracepoint`, `exit_tracepoint`, `tp_rcu_read_lock_bp`, `tp_rcu_read_unlock_bp`, `tp_rcu_dereference_sym_bp`, `tp_disable_destructors`, and `tp_get_destructors_state`. Global state includes weak `__tracepoints__disable_destructors` and volatile `ust_loglevel` from `usterr-signal-safe.h`.

Dependencies: unlike the other two libraries, this soname does not depend on `liblttng-ust.so.0`; it looks like a lower-level substrate. It depends on `libdl`, `libnuma`, `liburcu-bp`, `liburcu-cds`, `libpthread`, and `libc`. The visible RCU bridge exports and `tracepoint_dlopen`/destructor structs show that dynamic registration and deferred reclamation are central concerns.

Integration role: this library is the ABI hub that provider libraries rely on for registering static tracepoint tables (`lttng_ust_tracepoint * const *`) and runtime probes (`void (*)()` plus `data` and `signature`). The repeated `lttng_ust_tracepoint` layout is crucial: `name`, `state`, `probes`, `tracepoint_provider_ref`, `signature`, and 16 bytes of padding define the shared in-memory contract across providers.

Risks: this ABI mixes user-visible tracepoint registration with low-level synchronization and destructor control, so ordering bugs are a major concern. The weak destructor-disable symbol means behavior can change depending on link composition. The safe I/O layer reimplements `fflush`, `fvwrite`, `vfprintf`, `vsnprintf`, `mbrtowc`, and retrying `write/send`; those replacements are ABI-relevant and could diverge from libc semantics under edge cases.

Study notes: split the file mentally into two subsystems. `tracepoint.c` is the registration/RCU/destructor core; the `snprintf/` sources provide signal-safe logging utilities (`ust_safe_fflush`, `ust_safe_mbrtowc`, `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `patient_write`, `patient_send`, `init_usterr`). The most important source anchors are `tracepoint.c` lines 619-920 for probe/library registration and 968-1023 for init/exit/RCU/destructor helpers.
