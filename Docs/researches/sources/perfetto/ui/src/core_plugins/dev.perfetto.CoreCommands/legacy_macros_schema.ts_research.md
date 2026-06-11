# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.CoreCommands/legacy_macros_schema.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.CoreCommands/legacy_macros_schema.ts`
- Purpose: defines deprecated legacy macro settings schema for migration/backcompat.
- Important symbols/config: `legacyMacrosConfigSchema = z.record(z.string(), z.array(commandInvocationSchema).readonly())`; keys are macro names, values are command-invocation arrays.
- Dependencies/integration/risks: depends on `commandInvocationSchema` from command manager and `zod`; consumed by `CoreCommands` registration/migration. Risk: schema preserves old shape but does not encode extra migration constraints like ID prefix normalization.
