# Research: sources/perfetto/src/trace_processor/plugins/stack_functions/stack_functions.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/stack_functions/stack_functions.cc`
Implements three scalar functions: `CAT_STACKS`, `STACK_FROM_STACK_PROFILE_CALLSITE`, and `STACK_FROM_STACK_PROFILE_FRAME`. `CAT_STACKS` concatenates stack blobs or text frame names into a single `Stack` proto, iterating arguments in reverse because SQL passes root-first but the proto expects leaf-first append order; the other two validate integer IDs against storage tables and emit single-entry stack protos referencing frame or callsite ids, with optional callsite annotation. Dependencies include `protozero::HeapBuffered<Stack>`, generated profiler tables, `TraceStorage`, and SQLite utilities. Integration role: SQL-side stack construction primitives for later aggregation/export. Risks/study notes: these functions return opaque blob-encoded stack protos, so downstream consumers must agree on the same proto schema.
