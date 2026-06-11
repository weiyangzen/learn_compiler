# Research: sources/mold/third-party/zlib/contrib/vstudio/vc12/zlibvc.def

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/vstudio/vc12/zlibvc.def`
- Purpose: Visual Studio 2013-era DLL export definition for zlib/minizip.
- Important symbols/config: same ordinalized export surface as sibling `.def` files, with `VERSION 1.3.1` and MiniZip Zip64 writer/reader entries included.
- Dependencies: Windows/MSVC DLL build process.
- Integration role: ABI contract file rather than executable logic.
- Risks: exported ordinals are part of the binary interface; accidental renumbering or drift would be a breaking change.
- Study notes: useful as a binary-surface inventory for what this zlib fork exposes publicly on Windows.
