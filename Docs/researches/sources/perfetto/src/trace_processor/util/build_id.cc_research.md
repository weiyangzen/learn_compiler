# Research: sources/perfetto/src/trace_processor/util/build_id.cc

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/build_id.cc`
- Purpose: converts module/build IDs between raw bytes and hex-like textual forms, including a Chrome-specific workaround.
- Important symbols: local `HexToBinary` helpers, `IsHexModuleId`, `BuildId::FromHex`, `BuildId::ToHex`.
- Dependencies/integration: uses `base::StringView`, `base::ToHex`, logging checks; likely used in symbolization/profiling tables.
- Risks/study notes: `IsHexModuleId` is a size-33 heuristic, explicitly labeled a workaround for Chrome module IDs; malformed hex triggers `PERFETTO_CHECK(false)` in `HexToBinary(char)`.
