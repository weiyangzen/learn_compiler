# Research: sources/perfetto/src/trace_processor/util/symbolizer/local_symbolizer_unittest.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/local_symbolizer_unittest.cc`
Purpose: tests local JSON parsing and binary discovery/indexing behaviors.

Important symbols/configuration: includes synthetic ELF generator `CreateElfWithBuildId`, JSON-line parser test, indexer tests over temporary directory trees, symlink traversal tests, and finder tests for absolute paths, `base.apk!` stripping, filename-only lookup, and `.build-id` layout lookup.

Dependencies/integration: built only where local symbolizer exists; uses `TmpDirTree`, platform symlink APIs, and `elf.h`.

Risks/study notes: tests validate discovery heuristics more than subprocess symbolization. There is no visible test for cache semantics, Mach-O handling, kernel symbol lookup, or malformed JSON beyond simple success paths.
