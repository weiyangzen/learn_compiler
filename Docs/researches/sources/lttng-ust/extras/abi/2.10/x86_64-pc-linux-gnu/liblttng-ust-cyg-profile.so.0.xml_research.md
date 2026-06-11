# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile.so.0.xml

Source group: `group-007352-7344fbe8e13a`
Grouped report: `Docs/researches/groups/group-007352-7344fbe8e13a_research.md`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile.so.0.xml`
- Purpose: ABI manifest for the non-`fast` profiling interposer `liblttng-ust-cyg-profile.so.0`, built from `liblttng-ust-cyg-profile/lttng-ust-cyg-profile.c`.
- Important symbols: same functional surface as the `fast` variant, exporting `__cyg_profile_func_enter` and `__cyg_profile_func_exit`; tracepoint globals differ by provider namespace: `__tracepoint_lttng_ust_cyg_profile___func_entry`, `__tracepoint_lttng_ust_cyg_profile___func_exit`, and `__tracepoint_provider_lttng_ust_cyg_profile`.
- Configuration/data model: same 64-bit ABI and same recorded layouts for `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_dlopen`. The XML ties tracepoint declarations to `lttng-ust-cyg-profile.h` rather than the `-fast` header.
- Dependencies/integration: depends on the same LTTng, URCU, libc, pthread, dl, and rt DSOs as the `fast` library. The runtime model is again tracepoint-driven, with global tracepoint objects and a weak destructor-control variable.
- Risks/study notes: the `fast` and non-`fast` libraries are ABI-parallel but not identical because exported variable names differ. Consumers or tests that match on tracepoint/provider symbol names must treat them as separate contracts even though the function signatures are identical.
