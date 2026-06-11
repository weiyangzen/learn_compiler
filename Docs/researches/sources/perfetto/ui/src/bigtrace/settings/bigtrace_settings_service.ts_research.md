# Research: sources/perfetto/ui/src/bigtrace/settings/bigtrace_settings_service.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/settings/bigtrace_settings_service.ts`
Fetches backend-provided execution and metadata setting descriptors and maps them into local `SettingDescriptor`s with Zod schemas. Core logic lives in `toSettingDescriptor()`, `getExecutionSettings()`, `getMetadataSettings()`, `fetchSettings()`, and `getEndpoint()`; it also keeps separate abort controllers per endpoint. Risks include loose backend typing, manual JSON parsing instead of schema validation, and category/type semantics inferred from mutually exclusive backend fields.
