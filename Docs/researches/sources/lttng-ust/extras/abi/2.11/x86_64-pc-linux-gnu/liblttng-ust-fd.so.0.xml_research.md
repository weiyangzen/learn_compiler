# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-fd.so.0.xml

Source group: `group-007355-0ff7325174f4`
Grouped report: `Docs/researches/groups/group-007355-0ff7325174f4_research.md`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-fd.so.0.xml`
This file captures the ABI of `liblttng-ust-fd.so.0`, whose exported function surface is minimal: `close(int)` and `fclose(FILE*)`. The absence of additional exported tracepoint variables in this XML means the externally visible ABI is just libc-compatible wrappers for file-descriptor and stream closure paths.

The notable detail is that the ABI dump expands glibc’s internal `_IO_FILE` / `FILE` layout because `fclose` takes `FILE*`. That layout comes from system headers under `/usr/include`, so the XML includes a lot of libc structure detail that is probably incidental to the library’s logical API. Dependencies still include the core UST runtime libraries, implying the wrappers likely integrate with tracing internally even though no tracepoint symbols are exported here. Integration role is straightforward: this shared object can sit in front of standard fd/stdio close operations while remaining ABI-compatible with callers expecting libc signatures. Risks: wrappers on `close`/`fclose` are easy to make behaviorally wrong around errno preservation, double-close semantics, and stdio internals; also, the expanded `FILE` representation is libc-version-specific noise in ABI review. Study note: when comparing ABI changes, focus on the exported function signatures, not the serialized glibc private struct fields.
