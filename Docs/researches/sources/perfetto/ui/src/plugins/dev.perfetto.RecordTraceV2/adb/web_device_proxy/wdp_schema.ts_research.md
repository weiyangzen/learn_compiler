# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_schema.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_schema.ts`
- Purpose: Zod schemas/types for Web Device Proxy `/track-devices-json` responses.
- Important symbols: `WDP_DEVICE_SCHEMA`, `WDP_TRACK_DEVICES_SCHEMA`, inferred `WdpTrackDevicesResponse`, `WdpDevice`.
- Dependencies/integration: consumed by WDP target provider and target update handling.
- Risks/study notes: schema models only the documented response variants visible here; unknown proxy states will fail validation rather than degrade gracefully.
