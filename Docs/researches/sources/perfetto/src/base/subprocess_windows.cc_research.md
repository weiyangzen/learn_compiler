# Research: sources/perfetto/src/base/subprocess_windows.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/subprocess_windows.cc`
Windows backend for `Subprocess` using `CreateProcessA`, inherited handles, worker threads for stdin pumping and stdout/stderr draining, and `WaitForMultipleObjects` for process/output completion. Important symbols are `Start`, `StdinThread`, `StdoutErrThread`, `Wait`, and `Kill`; dependencies include Win32 process/handle APIs, `Pipe`, mutexes, and timing utilities. Risks/study notes: empty `exec_cmd` is invalid on Windows, environment override support is absent here, command quoting intentionally preserves PATH lookup behavior, and timeout semantics differ slightly because `Wait(0)` means wait forever in this file.
