# Research: sources/perfetto/src/base/thread_checker_unittest.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/thread_checker_unittest.cc`
Tests `ThreadChecker` basic validity, detach semantics, and copy behavior across threads. Integration role is specifying that copied checkers preserve the tracked thread until detached independently. Study point: detach is one-shot rebinding, not “allow any thread forever.”
