# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_msg.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_msg.ts`
- Purpose: encode/decode helpers for raw ADB protocol headers/payload framing.
- Important symbols/config: `ADB_MSG_SIZE`, `parseAdbMsgHdr()`, `encodeAdbMsg()`, `encodeAdbData()`, `generateChecksum()`, `adbMsgToString()`.
- Dependencies/integration: used by WebUSB ADB transport; validates command magic/checksum invariants.
- Risks/study notes: `cmdChecksum` and `magic` both read offset 20; assertions still validate the complement relation, but the duplicated variable naming is confusing for maintenance.
