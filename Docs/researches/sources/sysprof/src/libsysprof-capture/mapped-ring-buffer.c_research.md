# Research: sources/sysprof/src/libsysprof-capture/mapped-ring-buffer.c

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/src/libsysprof-capture/mapped-ring-buffer.c`
- Purpose: lock-free-ish shared-memory ring buffer with double-mapped body pages for zero-copy wraparound between a reader and writer.
- Key symbols/config: `MappedRingHeader { head, tail, offset, size }`; modes `READER/WRITER/READWRITE`; `map_head_and_body_twice()` creates `[HEAD|BODY|BODY]`; constructors for reader/writer/readwrite; writer API `allocate[_with_reserve]()` + `advance()`; reader API `drain()`, `is_empty()`, `clear()`.
- Dependencies/integration: uses `memfd`/tmpfs via `sysprof_memfd_create()`, `mmap`, atomics, `_sysprof_getpagesize()`, and internal allocation helpers; built into `libsysprof-capture` as low-level transport for capture streaming.
- Risks/study notes: protocol requires 8-byte alignment and frame self-delimiting; writer spins up to 1000 ms before permanent `has_failed`; correctness assumes only one logical reader/writer progression and careful coordination if `clear()` is used.
