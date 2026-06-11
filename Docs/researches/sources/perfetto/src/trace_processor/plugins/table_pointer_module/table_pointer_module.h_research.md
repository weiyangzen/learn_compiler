# Research: sources/perfetto/src/trace_processor/plugins/table_pointer_module/table_pointer_module.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/table_pointer_module/table_pointer_module.h`
Purpose: declares the table-pointer module, constants, cursor state, and plugin registration. Important configuration: `kBindableColumnCount=32`, hidden `tab` and `row`, eponymous-only module, read-only. Integration role: documents the SQL pattern for consuming returned table pointers from aggregate functions/macros. Risks: comments explicitly position it as low-level infrastructure, not end-user API; binding discipline is strict. Study note: `kModule = CreateModule()` depends on the static methods declared above, so header layout matters.
