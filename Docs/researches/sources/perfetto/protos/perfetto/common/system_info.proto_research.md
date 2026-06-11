# Research: sources/perfetto/protos/perfetto/common/system_info.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/system_info.proto`
- Purpose: trace metadata about host/device/system environment.
- Important symbols: `Utsname`; `SystemInfo` fields for Android build/manufacturer/SoC/storage/RAM/serial console, tracing service version, SDK version, page size, CPU count, timezone, `system_ram_bytes`.
- Integration role: emitted metadata for diagnostics, environment labeling, and potentially UI/analysis surfaces.
- Risks: many fields are version-gated in comments; `hz` is documented as not serialized as of v44, so readers should not assume presence.
- Study notes: comments distinguish host vs guest SoC and note Linux/Android-specific provenance.
