# Research: sources/perfetto/ui/src/base/file_utils.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/file_utils.ts`
- Purpose: human-readable file size formatting.
- Important symbol: `formatFileSize(bytes: bigint | number): string`.
- Dependencies: none.
- Integration role: presentation helper for downloads/uploads/file inspectors.
- Risks: converts bigint to `Number`, so very large values lose precision; no TB+ units or localization.
- Study notes: thresholds are binary (`1024`) but labels are plain `KB/MB/GB`.
