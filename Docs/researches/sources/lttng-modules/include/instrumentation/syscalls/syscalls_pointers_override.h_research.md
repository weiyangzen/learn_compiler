# Research: sources/lttng-modules/include/instrumentation/syscalls/syscalls_pointers_override.h

Source group: `group-007301-c52c4a4e7495`
Grouped report: `Docs/researches/groups/group-007301-c52c4a4e7495_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/syscalls_pointers_override.h`
- Purpose: shared manual overrides for pointer-heavy syscalls where raw pointer logging is not useful enough or where extra decoding is needed.
- Important symbols/config: overrides include `execve`, `clone`, `getcpu`, `pipe2`, `socketpair`, `open`/`openat` under `CONFIG_LTTNG_EXPERIMENTAL_BITWISE_ENUM`, and large custom event-code implementations for `select`, `pselect6`, `poll`, `ppoll`, `epoll_ctl`, `epoll_wait`, and `epoll_pwait`. It also contains compatibility handling for `sigaction`.
- Dependencies: extensive use of LTTng `SC_LTTNG_TRACEPOINT_EVENT_CODE`, `TP_locvar`, custom CTF types, mempool helpers (`lttng_tp_mempool_alloc/free`), and safe user-copy helper `lib_ring_buffer_copy_from_user_check_nofault`. Architecture guards restrict some overrides to ABIs whose userspace layouts are known.
- Integration role: this is the main “semantic enrichment” layer for pointer syscalls. It turns opaque user pointers into bounded arrays, decoded fd sets, pollfd arrays, epoll event sequences, and structured clone/open flags, improving trace usability without requiring readers to reconstruct userspace memory later.
- Risks/study notes: highest-complexity file in this group. The endian-specific `select` byte-walking macros deserve scrutiny; the big-endian loop starts at `sizeof(long)` and decrements to `0`, which looks like an off-by-one access risk. There is also a visible enum spelling anomaly `SIGVTALR` that may be a typo for `SIGVTALRM`. More generally, all deep-copy paths rely on bounded allocations and best-effort no-fault copying, so traces can legally contain truncated/zero-filled outputs via `overflow` or error fallbacks.
