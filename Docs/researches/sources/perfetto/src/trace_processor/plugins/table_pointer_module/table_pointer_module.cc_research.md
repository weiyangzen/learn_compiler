# Research: sources/perfetto/src/trace_processor/plugins/table_pointer_module/table_pointer_module.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/table_pointer_module/table_pointer_module.cc`
Purpose: implements `__intrinsic_table_ptr`, an eponymous virtual table that iterates over a passed dataframe pointer with dynamically bound columns. Important symbols: `Connect`, `BestIndex`, `Filter`, `Column`, `FindFunction`, and `TablePointerModulePlugin`. Dependencies include raw SQLite virtual table APIs, `dataframe::Dataframe`, `DataframeModule::SqliteResultCallback`, and a special binding function `__intrinsic_table_ptr_bind`. Integration role: workaround for SQLite’s fixed-schema requirement, enabling macros to materialize arbitrary returned table pointers by mapping `c0..c31` to actual dataframe column names at query time. Risks: requires dense bindings from `c0` upward; max 32 bindable columns; row constraints are forbidden; missing or duplicate bindings error out; runtime column lookup is linear by column name. Study notes: `FindFunction` hijacks `__intrinsic_table_ptr_bind` as a constraint opcode rather than a callable function, and `Rowid` is unsupported because the vtab is `WITHOUT ROWID`.
