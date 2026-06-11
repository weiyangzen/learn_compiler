# Research: sources/mold/third-party/zlib/contrib/vstudio/vc11/zlibvc.def

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/vstudio/vc11/zlibvc.def`
- Purpose: Visual Studio 2012-era export map for the same zlib/minizip DLL ABI.
- Important symbols/config: content matches the other `zlibvc.def` files, including ordinal assignments for zlib core, MiniZip, Zip64, gzfile, and CRC combination APIs.
- Dependencies: Windows linker `.def` consumption; requires implementation parity with exported names.
- Integration role: version-specific IDE directory, but ABI intent is stable across toolset generations.
- Risks: duplication across many `vc*` directories increases maintenance risk if one file diverges silently.
- Study notes: there is no visible per-toolset variation here beyond file placement.
