# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_proto_mapping.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_proto_mapping.h`
Purpose: centralizes mapping between winscope/static-table names and protobuf descriptors, allowed field subsets, grouping columns, interned-data tables, and row-skip policy. Important symbols are `GetProtoName`, `GetAllowedFields`, `GetAllowedFieldsPerRow`, `GetGroupIdColName`, `GetInternedDataTable`, and `ShouldSkipRow`; helper `GetWindowContainerType` reads `container_type` from a dataframe row. Dependencies span table specs, dataframe cell callbacks, `StringPool`, and trace storage. Integration role is shared policy used by args-inflation plugins and likely UI-facing SQL helpers. Risks/study: the header uses anonymous-namespace helpers and several policies are stringly typed (`container_type` names, column names), so schema/table renames must be kept in sync manually.
