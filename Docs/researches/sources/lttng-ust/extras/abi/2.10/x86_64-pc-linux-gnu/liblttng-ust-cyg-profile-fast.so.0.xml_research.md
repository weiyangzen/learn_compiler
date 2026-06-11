# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile-fast.so.0.xml

Source group: `group-007352-7344fbe8e13a`
Grouped report: `Docs/researches/groups/group-007352-7344fbe8e13a_research.md`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile-fast.so.0.xml`
- Purpose: ABI snapshot for `liblttng-ust-cyg-profile-fast.so.0`, describing exported ELF symbols, dependent DSOs, and the C-visible type/function layout compiled from `liblttng-ust-cyg-profile/lttng-ust-cyg-profile-fast.c`.
- Important symbols: exports only `__cyg_profile_func_enter(void*, void*)` and `__cyg_profile_func_exit(void*, void*)`; also exposes tracepoint state objects `__tracepoint_lttng_ust_cyg_profile_fast___func_entry`, `__tracepoint_lttng_ust_cyg_profile_fast___func_exit`, provider ref `__tracepoint_provider_lttng_ust_cyg_profile_fast`, and weak `__tracepoints__disable_destructors`.
- Configuration/data model: the ABI hard-codes 64-bit ELF/x86_64 layout and records exact sizes for `lttng_ust_tracepoint` (448 bits), `lttng_ust_tracepoint_probe` (128 bits), and `lttng_ust_tracepoint_dlopen` (384 bits). Those structs come from `tracepoint.h` and `tracepoint-types.h`, so header layout stability is part of this library ABI.
- Dependencies/integration: linked against `liblttng-ust`, `liblttng-ust-tracepoint`, `libdl`, `librt`, `libpthread`, `libc`, and `liburcu-*`; integration is through LTTng tracepoint registration/unregistration and RCU helper function pointers embedded in `lttng_ust_tracepoint_dlopen`.
- Risks/study notes: this ABI is extremely small at the function level, so compatibility hinges on symbol names, tracepoint object names, and struct layout. Any field reorder/resize in the shared tracepoint structs, or renaming the provider/tracepoints in `lttng-ust-cyg-profile-fast.h`, would be ABI-visible.
