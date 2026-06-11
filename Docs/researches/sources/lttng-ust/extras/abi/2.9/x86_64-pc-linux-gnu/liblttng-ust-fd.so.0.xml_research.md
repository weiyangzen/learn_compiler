# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-fd.so.0.xml

Source group: `group-007365-07941469332f`
Grouped report: `Docs/researches/groups/group-007365-07941469332f_research.md`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-fd.so.0.xml`
- Purpose: ABI snapshot for `liblttng-ust-fd.so.0`, a small interposition library exporting `close` and `fclose` plus a global `ust_loglevel`.
- Important symbols: `close(int)`, `fclose(FILE*)`, and `volatile ust_loglevel ust_loglevel` with enum values `UST_LOGLEVEL_UNKNOWN`, `UST_LOGLEVEL_NORMAL`, and `UST_LOGLEVEL_DEBUG`.
- Visible type/config surface: the ABI dump pulls in the full glibc `_IO_FILE` layout because `fclose` uses `FILE*`; it also references `usterr-signal-safe.h`, which is where the loglevel enum and variable are declared.
- Dependencies: depends on UST core, tracepoint runtime, `dl`, `rt`, URCU, `pthread`, and `libc`; unlike the earlier XMLs, no tracepoint variables are exported here.
- Integration role: likely provides FD/stream-close interception with runtime-controlled logging via `ust_loglevel`; the absence of tracepoint objects in this ABI file suggests the externally visible contract is just the wrapper functions and loglevel variable.
- Risks and study notes: the glibc `FILE` structure shown here is an analysis artifact of the signature and not a project-defined type; avoid treating its internal layout as an lttng-ust-owned contract. The real ABI risks are libc-compatible wrapper signatures and the global `ust_loglevel` symbol/type.
