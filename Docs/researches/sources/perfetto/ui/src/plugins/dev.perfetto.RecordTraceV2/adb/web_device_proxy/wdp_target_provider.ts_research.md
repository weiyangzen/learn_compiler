# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_target_provider.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_target_provider.ts`
- Purpose: target provider that maintains the global `/track-devices-json` websocket and maps WDP device state into `WebDeviceProxyTarget` instances.
- Important symbols/config: `WDP_URL`, `trackDevicesConn`, `connectIfNeeded()`, `destroyTrackDevicesConnection()`, `onTrackDevicesResponse()`.
- Dependencies/integration: uses `AsyncWebsocket`, `AsyncLazy`, popup-based origin allowlisting, Zod schema validation, provider `onTargetsChanged`.
- Risks/study notes: parsing errors on future messages are only logged; target cleanup relies on response deltas; hardcoded localhost ports are operational assumptions.
