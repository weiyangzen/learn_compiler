# Research: sources/lttng-tools/src/common/stream-descriptor.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/stream-descriptor.hpp`
Declares `input_stream_descriptor`, `output_stream_descriptor`, and combined `stream_descriptor`, all layered over `file_descriptor`. Important details are explicit raw-fd constructors, deleted copy operations, custom move assignment to handle the virtual base, and blocking-I/O semantics in comments.
Integration role is RAII plus typed intent for read-only/write-only/bidirectional descriptors. Study note: inheritance is shaped partly by old GCC limitations, which explains some boilerplate.
