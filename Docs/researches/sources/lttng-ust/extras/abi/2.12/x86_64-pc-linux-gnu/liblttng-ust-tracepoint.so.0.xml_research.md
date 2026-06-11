# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-tracepoint.so.0.xml

Source group: `group-007360-6ac1a321c039`
Grouped report: `Docs/researches/groups/group-007360-6ac1a321c039_research.md`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-tracepoint.so.0.xml`

This ABI corpus is the main tracepoint runtime surface. It combines two roles visible in the XML: core tracepoint registration/lifecycle management from `liblttng-ust/tracepoint.c`, and a bundled “safe stdio/snprintf” support layer from the `snprintf/` sources.

Important symbols/configuration:
- Soname is `liblttng-ust-tracepoint.so.0`.
- Core tracepoint exports include `__tracepoint_probe_register`, `__tracepoint_probe_unregister`, queue-release variants, `tracepoint_probe_register_noupdate`, `tracepoint_probe_unregister_noupdate`, `tracepoint_probe_update_all`, `tracepoint_register_lib`, `tracepoint_unregister_lib`, `tracepoint_set_new_tracepoint_cb`, `init_tracepoint`, and `exit_tracepoint`.
- Runtime control exports include `tp_rcu_read_lock_bp`, `tp_rcu_read_unlock_bp`, `tp_rcu_dereference_sym_bp`, `tp_disable_destructors`, `tp_get_destructors_state`, and weak global `__tracepoints__disable_destructors`.
- The safe I/O layer exports `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `ust_safe_mbrtowc`, `patient_write`, `patient_send`, plus lower-level helpers `__sflush`, `__sfvwrite`, and `__swsetup`.
- `ust_loglevel` is a volatile exported enum-backed global with values `UNKNOWN`, `NORMAL`, and `DEBUG`.

Dependencies and integration role:
- Depends on `libdl`, `libnuma`, `liburcu-bp`, `liburcu-cds`, `libpthread`, and `libc`.
- This library is clearly the shared substrate consumed by the pthread wrapper and Python agent: the common `tracepoint.h`/`tracepoint-types.h` structs and registration callbacks appear throughout all three ABI files.

Risks and study notes:
- The exported ABI is broad and includes many internal-looking `__*` symbols; that increases compatibility burden because consumers may bind to more than the intended public surface.
- Tracepoint registration APIs are tightly coupled to exact struct layouts for `lttng_ust_tracepoint` and probe arrays; ABI drift in those structs would be high impact.
- The bundled stdio-like layer exposes custom `LTTNG_UST_LFILE`/buffer types from `snprintf/various.h`; this is effectively a private libc-like ABI that merits careful review if reused outside the library.
- For study, separate `tracepoint.c` from the `snprintf/` subtree mentally: one manages probe/provider lifecycle and RCU/destructor hooks, the other provides signal-safe/logging-oriented formatting and patient write/send primitives.
