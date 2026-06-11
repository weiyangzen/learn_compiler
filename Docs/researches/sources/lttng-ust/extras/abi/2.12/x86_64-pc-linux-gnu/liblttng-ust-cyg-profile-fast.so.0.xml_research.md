# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile-fast.so.0.xml

Source group: `group-007358-2af8d0e0af4b`
Grouped report: `Docs/researches/groups/group-007358-2af8d0e0af4b_research.md`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile-fast.so.0.xml`
Purpose: ABI snapshot for `liblttng-ust-cyg-profile-fast.so.0`, documenting the exported interface of the “fast” cyg-profile helper on `elf-amd-x86_64`. It exposes only two functions, `__cyg_profile_func_enter(void*, void*)` and `__cyg_profile_func_exit(void*, void*)`, which strongly suggests GCC/Clang `-finstrument-functions` style hooks, plus provider-owned tracepoint objects for function entry/exit.

Important symbols/configuration: exported variables are `__tracepoint_lttng_ust_cyg_profile_fast___func_entry`, `__tracepoint_lttng_ust_cyg_profile_fast___func_exit`, and `__tracepoint_provider_lttng_ust_cyg_profile_fast`. The ABI embeds the internal tracepoint metadata layout: `struct lttng_ust_tracepoint` has `name`, `state`, `probes`, `tracepoint_provider_ref`, `signature`, and `padding[16]`; `struct lttng_ust_tracepoint_dlopen` and `struct lttng_ust_tracepoint_destructors_syms` expose dynamic registration and destructor-control hooks from `tracepoint.h`.

Dependencies: linked against `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `librt`, `libdl`, `libnuma`, `liburcu-bp`, `liburcu-cds`, `libpthread`, `libc`, and the ELF loader. Integration role: this shared object sits between compiler instrumentation callbacks and LTTng UST tracepoints. Risks/study notes: ABI is pointer-size and struct-layout sensitive; the tracepoint structs are effectively part of the binary contract. The “fast” variant’s practical behavioral difference is not visible here, only that its provider/header names differ (`lttng-ust-cyg-profile-fast.h`).
