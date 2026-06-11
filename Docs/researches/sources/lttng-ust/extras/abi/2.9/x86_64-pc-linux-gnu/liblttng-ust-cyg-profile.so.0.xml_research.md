# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile.so.0.xml

Source group: `group-007365-07941469332f`
Grouped report: `Docs/researches/groups/group-007365-07941469332f_research.md`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile.so.0.xml`
- Purpose: ABI snapshot for `liblttng-ust-cyg-profile.so.0`, another function-instrumentation library exposing the same `__cyg_profile_*` hooks but under the non-`fast` provider namespace.
- Important symbols: `__cyg_profile_func_enter(void*, void*)`, `__cyg_profile_func_exit(void*, void*)`, tracepoint objects `__tracepoint_lttng_ust_cyg_profile___func_entry` and `__tracepoint_lttng_ust_cyg_profile___func_exit`, provider ref `__tracepoint_provider_lttng_ust_cyg_profile`, and weak `__tracepoints__disable_destructors`.
- Visible type/config surface: the same `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_dlopen` layouts appear here, implying this library shares the standard UST tracepoint registration/runtime model.
- Dependencies: identical to the fast variant, including UST core, tracepoint runtime, URCU libraries, `libdl`, `librt`, `pthread`, and `libc`.
- Integration role: function entry/exit callbacks are wired to tracepoints declared in `liblttng-ust-cyg-profile/lttng-ust-cyg-profile.h`; consumers relying on provider names must distinguish this from the `fast` provider.
- Risks and study notes: the ABI report does not expose behavioral differences versus `-fast`; only symbol namespace, header source path, and tracepoint object names are visible. Compatibility work should treat the tracepoint/provider names as part of the stable external contract.
