# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-fork.so.0.xml

Source group: `group-007355-0ff7325174f4`
Grouped report: `Docs/researches/groups/group-007355-0ff7325174f4_research.md`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-fork.so.0.xml`
This ABI snapshot describes `liblttng-ust-fork.so.0`, which exports wrappers for process/thread creation APIs: `fork()`, `daemon(int, int)`, and variadic `clone(int (*)(void *), void *, int, void *, ...)`. The visible purpose is to intercept process-creation boundaries while preserving libc-compatible signatures.

Compared with the other libraries, this XML is intentionally sparse: there are no exported tracepoint objects or UST struct globals in the ABI surface, only the three function symbols. The key configuration point is the exact `clone` prototype, including its callback type and variadic tail, since that is easy to get wrong across libc/kernel interfaces. Dependencies still anchor the library in the UST runtime stack (`liblttng-ust`, tracepoint, RCU, pthread, libc), so the wrappers likely coordinate with tracing/runtime state internally. Integration role is “fork lifecycle shim” placed on top of libc process APIs. Risks are substantial despite the small ABI: `fork` and `daemon` have async-signal-safety and post-fork state constraints, while `clone` depends on flags and calling conventions that are notoriously fragile. Study note: because no tracepoint symbols are exported here, any tracing behavior is internal; the ABI review should center on exact function compatibility and symbol presence.
