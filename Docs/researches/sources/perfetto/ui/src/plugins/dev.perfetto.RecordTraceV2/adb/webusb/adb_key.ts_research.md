# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_key.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_key.ts`
- Purpose: browser-side ADB RSA key handling: generate, serialize, sign auth tokens, and encode the Android public-key wire format.
- Important symbols/config: `AdbKey`, 2048-bit RSA constants, `generateNewKeyPair()`, `sign()`, `getPublicKey()`, `bigIntToFixedByteArray()`.
- Dependencies/integration: uses WebCrypto JWK export plus `jsbn-rsa` for RSA math/formatting, and feeds WebUSB ADB auth.
- Risks/study notes: uses SHA-1-era ADB auth format by protocol requirement; key material is fully serializable JSON and must be handled carefully by callers.
