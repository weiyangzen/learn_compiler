# Research: sources/perfetto/src/trace_processor/plugins/tree_functions/tree_conversion.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/tree_functions/tree_conversion.h`
Purpose: declares the aggregate/scalar conversion functions. Important symbols: `TreeFromTable`, `TreeToTable`, and `UserData=StringPool`. Integration role: API surface consumed by plugin registration and likely macros. Study note: `TreeToTable` returns a dataframe pointer wrapped as `"TABLE"`.
