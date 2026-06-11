# Research: sources/perfetto/src/trace_processor/core/dataframe/BUILD.gn

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/BUILD.gn`
- BUILD file for the dataframe subsystem and its unit tests.
- Important configuration: `source_set("dataframe")` includes builders, cursors, query plan, specs/types, and depends on regex, containers, glob, common, interpreter, util.
- Integration role: assembles the columnar dataframe/query-engine substrate.
- Risks/study notes: tests depend on internal helpers and builder APIs, indicating active iteration on this subsystem.
