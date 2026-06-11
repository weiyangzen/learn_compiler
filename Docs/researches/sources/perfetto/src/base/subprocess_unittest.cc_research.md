# Research: sources/perfetto/src/base/subprocess_unittest.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/subprocess_unittest.cc`
Cross-platform contract tests for `Subprocess`, covering bad exec paths, stdout/stderr routing, stdin modes, large I/O, timeouts, destructor kill, move semantics, polling/wait behavior, and POSIX-only lambda entrypoints/fd preservation. Integration role is regression protection for subtle lifecycle and deadlock scenarios, especially around stalled stdin writes and process exit races. Study point: tests show output ordering is only what the merged pipe produces, not separately timestamped streams.
