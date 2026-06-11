# Research: sources/perfetto/src/trace_processor/util/symbolizer/subprocess.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/subprocess.h`
Purpose: small cross-platform wrapper for spawning and communicating with a child process over stdin/stdout pipes.

Important symbols/configuration: constructor takes executable plus argument vector; APIs are `Write` and `Read`. POSIX stores `base::Pipe`s and `pid_t`; Windows stores raw handle pointers.

Dependencies/integration: used specifically by `LLVMSymbolizerProcess` to drive `llvm-symbolizer`.

Risks/study notes: interface is intentionally minimal; there is no explicit process status/query API, only fire-and-forget lifetime tied to object destruction.
