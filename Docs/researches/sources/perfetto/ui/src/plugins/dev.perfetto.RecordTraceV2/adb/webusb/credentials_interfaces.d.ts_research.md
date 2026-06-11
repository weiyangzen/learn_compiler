# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/credentials_interfaces.d.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/credentials_interfaces.d.ts`
- Purpose: local TypeScript DOM type augmentation for `PasswordCredential`, missing in the project’s targeted lib.dom version.
- Important symbols: `PasswordCredentialData`, `PasswordCredential`, `PasswordCredentialRequestOptions`, trailing `export {}` to force module context.
- Dependencies/integration: unblocks `adb_key_manager.ts`.
- Risks/study notes: purely compile-time surface; must stay aligned with actual browser API shape.
