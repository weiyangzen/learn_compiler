# Research: sources/perfetto/src/trace_processor/util/proto_profiler_unittest.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/proto_profiler_unittest.cc`
Purpose: validates `SizeProfileComputer` on a known nested test proto and verifies returned field paths remain usable after `DescriptorPool` destruction. Important coverage includes repeated nested messages, scalar leaf accounting, overhead samples, and post-pool-lifetime path materialization. Integration role: regression protection for both traversal logic and ownership semantics of copied field/type names. Study note: the second test is especially valuable because it proves `FieldPath` stores owned strings rather than borrowing descriptor memory.
