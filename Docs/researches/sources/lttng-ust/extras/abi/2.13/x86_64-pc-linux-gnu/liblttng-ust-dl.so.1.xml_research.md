# Research: sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-dl.so.1.xml

Source group: `group-007362-1171d1b8e562`
Grouped report: `Docs/researches/groups/group-007362-1171d1b8e562_research.md`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-dl.so.1.xml`
- Purpose: ABI snapshot for `liblttng-ust-dl.so.1`, an interposition library around dynamic-loader APIs that also carries LTTng tracepoint metadata.
- Important symbols: exports `dlopen(const char*, int)`, `dlmopen(Lmid_t, const char*, int)`, and `dlclose(void*)` as defined functions, indicating wrapper/interposition behavior. Tracepoint globals referenced from `ust_dl.h` include `...___dlopen`, `...___dlmopen`, `...___build_id`, `...___debug_link`, and `...___dlclose`.
- Key configuration/types: one `abi-instr` block describes wrapper signatures in `lttng-ust-dl.c`, another describes provider/event metadata from `ust_dl.c`, and a third surfaces logging globals from `src/common/logging.c` (`lttng_ust_log_level`, `lttng_ust_log_critical_action`). `Lmid_t` from `<dlfcn.h>` is part of the exported ABI for `dlmopen`.
- Dependencies: depends on the usual LTTng UST libraries and standard runtime libs including `libdl`; the ELF loader is also listed.
- Integration role: sits on the dynamic loading path, emits LTTng events about library loading/unloading and related debug/build-id metadata, and shares common logging state with the wider project.
- Risks: interposing loader functions is recursion-prone and sensitive to exact libc/libdl signatures; exposing `dlopen`/`dlmopen`/`dlclose` means ABI drift against glibc declarations is high impact. The presence of separate metadata and logging blocks also means non-wrapper globals participate in ABI review.
- Study notes: the tracepoint names imply richer event coverage than just open/close, specifically build-id and debug-link reporting, but only the ABI surface is visible here, not the extraction logic.
