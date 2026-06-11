# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-fork.so.0.xml

Source group: `group-007352-7344fbe8e13a`
Grouped report: `Docs/researches/groups/group-007352-7344fbe8e13a_research.md`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-fork.so.0.xml`
- Purpose: ABI manifest for `liblttng-ust-fork.so.0`, covering process-creation-related interposed functions compiled from `liblttng-ust-fork/ustfork.c`.
- Important symbols: exports `fork()`, `daemon(int, int)`, and variadic `clone(int (*)(void*), void*, int, void*, ...)`. No exported tracepoint objects are present in this XML.
- Configuration/data model: the ABI records only the minimal types needed for these signatures: `pid_t`, `void*`, `int`, and the callback function-pointer type used by `clone`. This is a lean interposer contract compared with the tracepoint-heavy libraries above.
- Dependencies/integration: linked against the standard LTTng/URCU/glibc support set except no loader dependency symbol is exposed beyond `libdl.so.2` in `elf-needed`. Integration role is process-lifecycle interception at libc boundary points.
- Risks/study notes: `clone` is the sharp edge here because its variadic signature and callback pointer must exactly match libc expectations. ABI checks for this library should pay attention to calling convention, variadic preservation, and the fact that `fork` returns `pid_t` while `daemon` and `clone` return `int`.
