# Research: sources/perfetto/protos/perfetto/trace/system_info/gpu_info.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/system_info/gpu_info.proto`
Purpose: describes GPUs present on the device. Important symbols: `GpuInfo.Gpu`, user-facing `name`, `vendor`, `model`, `architecture`, binary `uuid`, `pci_bdf`, and repeated vendor `extra_info` key/value pairs. Integration role: `TracePacket.gpu_info`; list index is the `gpu_id` join key elsewhere. Risks/study: UI naming expectations are explicitly encoded in comments; producers should disambiguate duplicate names themselves.
