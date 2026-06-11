# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-fork.so.0.xml

Source group: `group-007358-2af8d0e0af4b`
Grouped report: `Docs/researches/groups/group-007358-2af8d0e0af4b_research.md`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-fork.so.0.xml`
Purpose: ABI snapshot for a process-control interposition library. It exports wrappers for `fork`, `daemon`, `clone`, namespace operations (`setns`, `unshare`), and many UID/GID mutation calls (`setuid`, `seteuid`, `setreuid`, `setresuid`, `setgid`, `setegid`, `setregid`, `setresgid`).

Important symbols/configuration: only function exports are listed; there are no provider/tracepoint object exports in this XML. The ABI records exact libc signatures, including `clone(int (void*)*, void*, int, void*, ...)`, `fork() -> pid_t`, and the UID/GID typedef chains from glibc headers. Line references in `ustfork.c` show broad coverage from simple privilege changes through namespace and process creation operations.

Dependencies: same UST/runtime dependency stack as other helper libraries, without extra special-purpose DSOs beyond libc/pthread/dl/URCU/NUMA/RT. Integration role: interposition layer around APIs that materially change process identity or execution topology, useful for trace continuity across forks/clones and credential changes. Risks/study notes: this is the most semantically dangerous wrapper set in the group because these calls affect process lifetime, privilege, and namespaces. Any mismatch in variadic `clone` handling, post-fork state management, or credential-call passthrough would be high impact. The ABI file does not expose the tracing side effects, only the interception surface.
