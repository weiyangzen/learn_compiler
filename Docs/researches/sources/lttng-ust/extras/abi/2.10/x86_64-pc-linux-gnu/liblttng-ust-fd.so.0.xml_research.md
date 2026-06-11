# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-fd.so.0.xml

Source group: `group-007352-7344fbe8e13a`
Grouped report: `Docs/researches/groups/group-007352-7344fbe8e13a_research.md`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-fd.so.0.xml`
- Purpose: ABI snapshot for `liblttng-ust-fd.so.0`, exposing wrappers for file-descriptor and stream close operations from `liblttng-ust-fd/lttng-ust-fd.c`.
- Important symbols: only `close(int)` and `fclose(FILE*)` are exported. No tracepoint globals are listed in this XML, unlike the profiling and loader libraries.
- Configuration/data model: the `fclose` signature pulls in the full glibc `_IO_FILE` layout through `FILE`, including internal fields like `_fileno`, offsets, locks, and codecvt pointers. That does not mean the library exports the type, but it means the ABI dump is tied to the platform libc type model used at build time.
- Dependencies/integration: depends on `liblttng-ust`, `liblttng-ust-tracepoint`, `libdl`, `librt`, `libpthread`, `libc`, and `liburcu-*`. Based on the exported surface, its integration role is libc interposition around descriptor/stream closure paths.
- Risks/study notes: because only `close`/`fclose` are exported, symbol interposition correctness is the main contract. The captured `FILE` internals are libc-specific and platform-specific, so ABI comparisons across libc variants or architectures would need care even if the public function surface remains unchanged.
