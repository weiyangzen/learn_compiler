# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile.so.0.xml

Source group: `group-007355-0ff7325174f4`
Grouped report: `Docs/researches/groups/group-007355-0ff7325174f4_research.md`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile.so.0.xml`
This is the ABI description for `liblttng-ust-cyg-profile.so.0`, another instrumentation bridge library exporting `__cyg_profile_func_enter` and `__cyg_profile_func_exit`. Its companion exported tracepoint objects are `__tracepoint_lttng_ust_cyg_profile___func_entry`, `__tracepoint_lttng_ust_cyg_profile___func_exit`, and `__tracepoint_provider_lttng_ust_cyg_profile`, indicating the same overall integration pattern as the `-fast` library: compiler-generated function-entry/exit callbacks are surfaced as UST tracepoints.

The ABI-visible support types and globals are effectively the same as the fast variant: `lttng_ust_tracepoint*` structures, dynamic loader registration hooks, and destructor-state hooks from UST headers. Dependency closure is also the same, anchored on `liblttng-ust.so.0` and `liblttng-ust-tracepoint.so.0`. Integration role is therefore “drop-in UST instrumentation endpoint” for binaries built with function instrumentation. Main risk is confusing this library with `liblttng-ust-cyg-profile-fast`: both have the same exported hook function signatures, so behavioral/perf distinctions must come from implementation, not ABI. Study note: header references differ (`lttng-ust-cyg-profile.h` vs `...-fast.h`), which is the main visible clue that tracepoint provider names are distinct and tools must bind to the matching provider.
