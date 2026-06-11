# Research: sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-fork.so.1.xml

Source group: `group-007362-1171d1b8e562`
Grouped report: `Docs/researches/groups/group-007362-1171d1b8e562_research.md`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-fork.so.1.xml`
- Purpose: ABI snapshot for `liblttng-ust-fork.so.1`, an interposition layer around process creation, namespace, and credential-changing libc calls.
- Important symbols: exports wrappers for `fork`, `daemon`, `clone`, `setns`, `unshare`, `setuid`, `setgid`, `seteuid`, `setegid`, `setreuid`, `setregid`, `setresuid`, and `setresgid`, all defined from `ustfork.c`.
- Key configuration/types: ABI-relevant scalar types are mostly libc typedefs `pid_t`, `uid_t`, and `gid_t`, plus the callback type for `clone(int (*)(void *), void *, int, void *, ...)`. This file is mostly about function signatures rather than complex project-owned structs.
- Dependencies: depends on LTTng UST core/tracepoint/common and standard runtime libraries, but this excerpt shows no extra project-global variables or tracepoint descriptor structs.
- Integration role: the library sits on high-risk process/state transition APIs, presumably to keep tracing behavior coherent across forks, daemonization, namespace transitions, and UID/GID changes.
- Risks: these wrappers are semantically delicate because they intercept process-control and privilege APIs; even small signature or calling-convention mismatches would be severe. `clone` is especially sensitive due to its callback and variadic tail. The absence of visible project-local structs suggests the main ABI liability is correct libc compatibility.
- Study notes: line references show broad coverage across `ustfork.c`, with `daemon`/`fork` at the top and namespace/credential functions later, which suggests the source is organized as a family of wrappers rather than a single central entry point.
