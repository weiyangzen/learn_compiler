# Research: sources/perfetto/src/trace_processor/core/plugin/registration.h

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/plugin/registration.h`
Purpose: shared registration structs for SQL functions, aggregates, window functions, dataframes, SQLite modules, and dynamic/static table functions. Key symbols are `FunctionRegistration`, `AggregateFunctionRegistration`, `WindowFunctionRegistration`, `PluginDataframe`, `SqliteModuleRegistration`, helper templates `MakeSqliteModule`, and abstract `StaticTableFunction` with nested `Cursor`.

Dependencies: `base::Status`, SQL basic types, dataframe specs, and SQLite C API forward declarations. Integration role: this header is the data interchange layer between plugins and the core SQL/trace-processor initialization code. Risks: many fields are raw pointers/function pointers with optional destructors, so ownership must be set correctly by callers; `StaticTableFunction::Cursor` stores last-run status/dataframe pointer and assumes callers respect that protocol. Study notes: `PluginDataframe.indexes` is a post-finalization attachment mechanism, not an index object itself.
