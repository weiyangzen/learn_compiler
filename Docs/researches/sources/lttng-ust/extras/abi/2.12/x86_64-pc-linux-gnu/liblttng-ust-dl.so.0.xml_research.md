# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-dl.so.0.xml

Source group: `group-007358-2af8d0e0af4b`
Grouped report: `Docs/researches/groups/group-007358-2af8d0e0af4b_research.md`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-dl.so.0.xml`
Purpose: ABI snapshot for the UST library that wraps dynamic-loader entry points. It exports interposed `dlopen`, `dlmopen`, and `dlclose`, and declares tracepoint objects for loader-related events.

Important symbols/configuration: exported tracepoint variables are `__tracepoint_lttng_ust_dl___dlopen`, `__tracepoint_lttng_ust_dl___dlmopen`, `__tracepoint_lttng_ust_dl___build_id`, `__tracepoint_lttng_ust_dl___debug_link`, `__tracepoint_lttng_ust_dl___dlclose`, plus `__tracepoint_provider_lttng_ust_dl`. The ABI records `dlmopen(Lmid_t, const char*, int)`, so namespace-aware loading is explicitly supported. `Lmid_t` is imported from `/usr/include/dlfcn.h`. Two compilation units are reflected: `lttng-ust-dl.c` for the exported wrappers and `ust_dl.c` for the provider variable definition.

Dependencies: same core UST/runtime set as the cyg-profile libraries, including `libdl` and the dynamic loader itself, which is expected for loader interposition. Integration role: preload/interposition layer that turns dynamic loading and unloading activity into UST tracepoints, with extra events for ELF metadata such as build IDs and debug links. Risks/study notes: this module is highly ABI- and libc-coupled because it re-exports standard loader symbols; small signature or namespace mistakes would break application compatibility. The manifest shows event names but not event field schemas, so follow-up should inspect `ust_dl.h` if payload shape matters.
