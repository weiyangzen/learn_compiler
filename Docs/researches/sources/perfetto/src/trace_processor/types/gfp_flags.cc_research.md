# Research: sources/perfetto/src/trace_processor/types/gfp_flags.cc

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/types/gfp_flags.cc`
- Purpose: converts Linux GFP allocation flag bitmasks into human-readable strings with kernel-version-sensitive decoding.
- Important symbols: version tables `v3_4`, `v3_10`, `v4_4`, `v4_14`; `GetBitmaskVersion`; `WriteGfpFlag`.
- Dependencies/integration: uses `VersionNumber` and `base::DynamicStringWriter`; intended for ftrace event decoding/display.
- Risks/study notes: comments admit decoding before 3.4 and after 4.14 may be inaccurate; table order matters because parsing greedily strips composite masks before leftovers are appended as hex.
