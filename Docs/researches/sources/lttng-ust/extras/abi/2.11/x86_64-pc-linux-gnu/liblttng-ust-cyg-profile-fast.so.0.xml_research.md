# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile-fast.so.0.xml

Source group: `group-007355-0ff7325174f4`
Grouped report: `Docs/researches/groups/group-007355-0ff7325174f4_research.md`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile-fast.so.0.xml`
This ABI snapshot describes `liblttng-ust-cyg-profile-fast.so.0`, a C99 ELF shared object that exports the compiler hook symbols `__cyg_profile_func_enter(void*, void*)` and `__cyg_profile_func_exit(void*, void*)`. It also exports LTTng UST tracepoint objects `__tracepoint_lttng_ust_cyg_profile_fast___func_entry`, `__tracepoint_lttng_ust_cyg_profile_fast___func_exit`, and provider ref `__tracepoint_provider_lttng_ust_cyg_profile_fast`, so the library’s visible role is translating GCC/Clang `-finstrument-functions` callbacks into UST tracepoints.

Important ABI-visible types are `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_tracepoint_dlopen`, and `lttng_ust_tracepoint_destructors_syms`, all pulled from shared UST headers. The `tracepoint_dlopen` and destructor-symbol globals show this module participates in UST’s dynamic tracepoint registration plumbing, not just standalone callbacks. Dependencies are the standard UST runtime stack: `liblttng-ust`, `liblttng-ust-tracepoint`, `liburcu-*`, plus `libdl`, `librt`, `libpthread`, `libnuma`, and libc/loader. Risk-wise, the ABI is tiny but highly sensitive: the two exported hook names must exactly match compiler instrumentation expectations, and tracepoint struct layout stability matters across UST versions. Study note: the XML shows ABI shape only; any semantic difference between “fast” and the non-fast variant is not visible here.
