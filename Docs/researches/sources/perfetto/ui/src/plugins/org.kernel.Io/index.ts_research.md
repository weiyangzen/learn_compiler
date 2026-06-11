# Research: sources/perfetto/ui/src/plugins/org.kernel.Io/index.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.Io/index.ts`
- Purpose: plugin that materializes queued block-I/O counter tracks per device after loading `linux.block_io`.
- Important symbols: plugin id `dev.perfetto.Io`, `lookupDevices`, generated URIs `/queued_io_request_count/device_${id}`, and `CounterTrack.createMaterialized`.
- Dependencies: `Trace.engine`, `TrackNode`, `CounterTrack`, trace-processor helpers `linux_device_major_id` and `linux_device_minor_id`.
- Integration role: discovers devices from trace-processor SQL, registers one counter track per device, and groups them under a workspace summary node.
- Risk/study note: device metadata is passed around as loose `{[key: string]: number}` objects; stronger typing would make this less error-prone.
