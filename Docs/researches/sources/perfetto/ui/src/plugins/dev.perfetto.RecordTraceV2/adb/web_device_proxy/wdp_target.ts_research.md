# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_target.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_target.ts`
- Purpose: `RecordingTarget` implementation for Android tracing via Google Web Device Proxy.
- Important symbols: `WebDeviceProxyTarget`, `deviceReady()`, `connectIfNeeded()` with popup authorization flow, `updateWdpState()`, `startTracing()/getServiceState()`.
- Dependencies/integration: wraps `AdbWebsocketDevice` in `WEB_DEVICE_PROXY` mode, reuses Android preflight/tracing-session helpers, uses `AsyncLazy`.
- Risks/study notes: authorization recovery is timed with a fixed 250 ms delay; current readiness logic only accepts `proxyStatus=ADB` and `adbStatus=DEVICE`.
