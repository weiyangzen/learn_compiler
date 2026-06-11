# Research: sources/perfetto/src/trace_processor/types/gfp_flags.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/types/gfp_flags.h`
- Purpose: declaration for GFP flag rendering.
- Important symbols: `WriteGfpFlag(uint64_t, std::optional<VersionNumber>, base::DynamicStringWriter*)`.
- Dependencies: Perfetto dynamic string writer and `version_number.h`.
- Integration/risk: caller must provide the right kernel version or accept fallback-to-default decoding; output is presentation-oriented, not round-trippable.
