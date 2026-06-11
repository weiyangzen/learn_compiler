# Research: sources/mold/third-party/zlib/contrib/vstudio/vc10/zlibvc.def

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/vstudio/vc10/zlibvc.def`
- Purpose: module-definition file fixing the exported symbol set and ordinals for the Visual Studio 2010 zlib/minizip DLL build.
- Important symbols/config: exports core zlib APIs, MiniZip unzip/zip APIs, Win32 filefunc helpers, and newer CRC/combine/gz APIs up through ordinals `176`-`178`; `VERSION 1.3.1`.
- Dependencies: tied to Windows DLL tooling and to the exact presence of named functions in the linked objects.
- Integration role: preserves ABI compatibility by pinning ordinals, including legacy MiniZip entries and Zip64 variants.
- Risks: any mismatch between implementation and this export list breaks DLL linking/compatibility; comments show historical accretion, so omissions/additions must be managed carefully.
- Study notes: compare against `zip.h` to see which MiniZip writer functions are exported and which internal helpers are intentionally hidden.
