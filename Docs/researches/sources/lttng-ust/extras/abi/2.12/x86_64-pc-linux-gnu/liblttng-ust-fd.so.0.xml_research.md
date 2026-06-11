# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-fd.so.0.xml

Source group: `group-007358-2af8d0e0af4b`
Grouped report: `Docs/researches/groups/group-007358-2af8d0e0af4b_research.md`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-fd.so.0.xml`
Purpose: ABI description for a small interposition library around file-descriptor teardown APIs. It exports only `close(int)` and `fclose(FILE*)`.

Important symbols/configuration: no custom tracepoint variables are exposed in this snapshot; the ABI mainly captures the wrapper signatures and the full glibc `FILE` layout needed for `fclose(FILE*)`. The presence of the full `_IO_FILE` structure from glibc headers means the generated ABI model depends on libc’s concrete stdio representation, even though the exported symbol is just `fclose`.

Dependencies: linked against the standard UST core set and libc/pthread/runtime libraries, but unlike the `dl` library it does not list the ELF loader explicitly in `elf-needed`. Integration role: likely a close/fclose interception point for tracing fd or stream closure, but the manifest only proves symbol interposition, not emitted events. Risks/study notes: interposing `close`/`fclose` is behaviorally sensitive because these are ubiquitous libc APIs. The captured `FILE` internals are platform/libc specific and should not be mistaken for a stable cross-libc contract; they matter here only because the ABI tool encoded the concrete parameter type.
