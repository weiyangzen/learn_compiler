# Research: sources/perfetto/src/trace_processor/plugins/ancestor/ancestor_impl.h

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/ancestor/ancestor_impl.h`
Defines the `Ancestor` static table-function class, cursor subclasses, enum `Type`, and test-visible `GetAncestorSlices` helper. Important dependencies are generated tables (`tables_py.h`), storage tables, and `StaticTableFunction`. Risk is that `Type` numeric values and table schema copies must remain coherent with callers and generated table definitions.
