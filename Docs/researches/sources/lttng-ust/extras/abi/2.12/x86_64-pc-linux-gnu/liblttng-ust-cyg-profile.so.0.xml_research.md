# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile.so.0.xml

Source group: `group-007358-2af8d0e0af4b`
Grouped report: `Docs/researches/groups/group-007358-2af8d0e0af4b_research.md`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile.so.0.xml`
Purpose: ABI description for the non-`fast` cyg-profile library. Like the `fast` variant, it exports only `__cyg_profile_func_enter` and `__cyg_profile_func_exit`, indicating the same compiler-instrumentation integration point.

Important symbols/configuration: exported provider variables are `__tracepoint_lttng_ust_cyg_profile___func_entry`, `__tracepoint_lttng_ust_cyg_profile___func_exit`, and `__tracepoint_provider_lttng_ust_cyg_profile`. The same UST tracepoint support types are present: `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_tracepoint_dlopen`, and `lttng_ust_tracepoint_destructors_syms`, with the same field layout as the `fast` ABI file. File references point to `lttng-ust-cyg-profile.h` and `lttng-ust-cyg-profile.c`.

Dependencies: identical runtime dependencies to the `fast` build, including UST core/tracepoint libraries plus `libdl`, `liburcu-*`, and threading/runtime libs. Integration role: normal cyg-profile instrumentation provider for UST trace emission. Risks/study notes: this ABI is nearly isomorphic to the `fast` variant, so compatibility analysis should focus on symbol namespace and the backing header/source pair rather than function signatures. The ABI file alone does not show event payload differences, only exported hook and tracepoint object presence.
