# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile-fast.so.0.xml

Source group: `group-007365-07941469332f`
Grouped report: `Docs/researches/groups/group-007365-07941469332f_research.md`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile-fast.so.0.xml`
- Purpose: ABI snapshot for `liblttng-ust-cyg-profile-fast.so.0`, a C99 shared object exposing GCC/Clang `-finstrument-functions` hooks through LTTng UST tracepoints.
- Important symbols: exports only `__cyg_profile_func_enter(void*, void*)` and `__cyg_profile_func_exit(void*, void*)`; exports tracepoint state objects `__tracepoint_lttng_ust_cyg_profile_fast___func_entry`, `__tracepoint_lttng_ust_cyg_profile_fast___func_exit`, provider ref `__tracepoint_provider_lttng_ust_cyg_profile_fast`, and weak `__tracepoints__disable_destructors`.
- Visible type/config surface: `lttng_ust_tracepoint` is 448 bits with fields `name`, `state`, `probes`, `tracepoint_provider_ref`, `signature`, `padding[16]`; `lttng_ust_tracepoint_dlopen` carries late-binding hooks for tracepoint register/unregister and URCU helpers via `tracepoint.h`.
- Dependencies: linked against `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `librt`, `libdl`, `liburcu-bp`, `liburcu-cds`, `libpthread`, `libc`, and the x86-64 ELF loader.
- Integration role: this library sits at the instrumentation boundary; compiled code calls the two `__cyg_profile_*` entry points, which then route into the `lttng_ust_cyg_profile_fast` provider tracepoints defined in `lttng-ust-cyg-profile-fast.h`.
- Risks and study notes: ABI stability depends on exact exported symbol names and `lttng_ust_tracepoint` layout; the “fast” variant’s external ABI is almost minimal, so most compatibility risk is in tracepoint object layout and provider naming rather than function signatures. Compare with the non-fast variant: signatures are identical, but provider/tracepoint symbol names and header paths differ.
