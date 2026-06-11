# Research: sources/perfetto/src/tracing/core/BUILD.gn

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/core/BUILD.gn`
- Purpose: builds platform-independent tracing core, its unit tests, and test-support trace writer utilities.
- Important configuration: `source_set("core")` includes shared memory ABI, arbiter, trace packet/writer internals; tests cover ID allocator, patch list, null writer, shared memory ABI, trace packet/writer.
- Dependencies: public ext tracing core headers, protozero, base, zero-copy trace protos.
- Integration role: foundational library beneath both client API and service paths.
- Risks: some tests excluded on Windows because `test_task_runner` is unavailable, so cross-platform coverage differs.
