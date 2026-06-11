# Research: sources/mold/third-party/zlib/contrib/vstudio/vc9/zlibvc.def

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/vstudio/vc9/zlibvc.def`
- Purpose: Visual Studio 2008-era export definition for the zlib DLL.
- Important symbols/config: same core/minizip/Zip64 export surface and ordinals as later VS directories.
- Dependencies: MSVC/Windows DLL tooling.
- Integration role: preserves backward-compatible export naming/ordinal behavior for older Windows toolchains.
- Risks: maintaining identical ABI files across old/new toolsets is repetitive and easy to desynchronize.
- Study notes: this file reinforces that ABI stability is handled outside headers through `.def` files.
