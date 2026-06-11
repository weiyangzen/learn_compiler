# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-fork.so.0.xml

Source group: `group-007365-07941469332f`
Grouped report: `Docs/researches/groups/group-007365-07941469332f_research.md`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-fork.so.0.xml`
- Purpose: ABI snapshot for `liblttng-ust-fork.so.0`, exporting process-creation-related functions `fork`, `daemon`, and `clone`.
- Important symbols: `fork()` returning `pid_t`, `daemon(int, int)`, and variadic `clone(int (*)(void*), void*, int, void*, ...)`.
- Visible type/config surface: minimal compared with the other XMLs; no exported variables or tracepoint objects are shown, only the function signatures plus `pid_t`/`__pid_t` typedefs and the `clone` callback function-pointer type.
- Dependencies: linked against UST core, tracepoint runtime, `dl`, `rt`, URCU, `pthread`, and `libc`.
- Integration role: likely serves as an interposition layer around process/thread creation primitives so UST can react to fork/daemon/clone boundaries, but the ABI file only proves the wrappers exist with libc-compatible signatures.
- Risks and study notes: `clone` is the highest-risk ABI point because of its callback pointer and variadic tail; even small signature drift would break interposition. This file exposes a much thinner surface than the profile/dl libraries, so compatibility review should focus on exact libc signature matching rather than project-specific structs.
