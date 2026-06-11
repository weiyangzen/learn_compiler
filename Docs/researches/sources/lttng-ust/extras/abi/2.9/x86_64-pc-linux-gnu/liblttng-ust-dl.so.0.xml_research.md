# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-dl.so.0.xml

Source group: `group-007365-07941469332f`
Grouped report: `Docs/researches/groups/group-007365-07941469332f_research.md`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-dl.so.0.xml`
- Purpose: ABI snapshot for `liblttng-ust-dl.so.0`, a shared object that exports `dlopen`, `dlmopen`, and `dlclose`, indicating interposition around dynamic-loader activity with LTTng tracepoints.
- Important symbols: functions `dlopen(const char*, int)`, `dlmopen(Lmid_t, const char*, int)`, and `dlclose(void*)`; tracepoint objects for `__dlopen`, `__dlmopen`, `__build_id`, `__debug_link`, and `__dlclose`; provider ref `__tracepoint_provider_lttng_ust_dl`; weak `__tracepoints__disable_destructors`.
- Visible type/config surface: imports `Lmid_t` from `/usr/include/dlfcn.h`; reuses the standard UST tracepoint and late-binding structs; a second `abi-instr` block contributes only the provider symbol from `ust_dl.c`, showing the ABI corpus spans multiple translation units.
- Dependencies: same core UST, tracepoint, URCU, `dl`, `rt`, `pthread`, `libc`, and ELF loader dependencies as other interposition libraries.
- Integration role: this library appears to sit in front of libc/libdl loader APIs and emit rich loader-related tracepoints, including metadata-oriented events (`build_id`, `debug_link`) in addition to call wrappers.
- Risks and study notes: interposing standard loader functions is ABI-sensitive because exact libc-compatible signatures matter; `dlmopen` adds namespace-sensitive behavior via `Lmid_t`. The extra tracepoint objects suggest consumers may depend on more than just call entry/exit. When studying changes, check both the exported wrapper signatures and the provider symbol block.
