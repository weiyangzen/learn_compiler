# Research: sources/perfetto/examples/shared_lib/example_shlib_data_source.c

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/examples/shared_lib/example_shlib_data_source.c`
C API custom-data-source example using `PerfettoProducerInit`, `PerfettoDsRegister`, and `PERFETTO_DS_TRACE` to emit nested protobuf packets in an infinite loop. The write path exercises generated `.pzc.h` proto setters and packet begin/end helpers; the large trailing include list is an ABI/header-compatibility compile check for the entire public C surface. Main risks are intentional demo simplicity: infinite emission loop, fixed timestamp `42`, and compile-only coverage of many headers without runtime assertions.
