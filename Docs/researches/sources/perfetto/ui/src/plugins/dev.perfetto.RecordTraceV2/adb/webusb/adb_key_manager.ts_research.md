# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_key_manager.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_key_manager.ts`
- Purpose: cached/browser-persisted ADB key lookup and creation policy for WebUSB auth.
- Important symbols/config: `KEY_IN_MEMORY_TIMEOUT` (30 min), `getOrCreateKey()`, `storeKeyInBrowserCredentials()`, `hasPasswordCredential()`.
- Dependencies/integration: uses `AsyncLazy`, browser Credentials API, `assetSrc()` for credential icon, `AdbKey`.
- Risks/study notes: falls back to `confirm()` UX for regeneration; stored credential access behavior depends on browser PasswordCredential support and silent-access policy.
