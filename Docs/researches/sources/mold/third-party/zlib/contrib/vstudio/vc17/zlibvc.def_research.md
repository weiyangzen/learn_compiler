# Research: sources/mold/third-party/zlib/contrib/vstudio/vc17/zlibvc.def

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/vstudio/vc17/zlibvc.def`
- Purpose: Visual Studio 2022-era export map for zlib/minizip.
- Important symbols/config: still declares `VERSION 1.3.1` and the same ordinal table as earlier toolsets.
- Dependencies: Windows DLL build/link pipeline.
- Integration role: newest visible VS toolset packaging of the same ABI.
- Risks: the unchanged list suggests compatibility is prioritized over pruning, so deprecated-but-exported symbols likely remain frozen.
- Study notes: compare with source exports when investigating Windows-specific symbol availability rather than relying on headers alone.
