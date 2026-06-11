# Research: sources/mold/third-party/zlib/contrib/vstudio/vc14/zlibvc.def

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/vstudio/vc14/zlibvc.def`
- Purpose: Visual Studio 2015-era export definition for the zlib DLL.
- Important symbols/config: exports the same broad API surface, including `zipOpenNewFileInZip4_64`, `crc32_combine_*`, and `gzfread/gzfwrite`.
- Dependencies: Windows linker and matching object/library symbols.
- Integration role: keeps the Windows binary surface stable across toolset upgrades.
- Risks: file duplication means ABI edits must be synchronized manually across all `vc*` directories.
- Study notes: presence of MiniZip and `fill_win32_filefunc64*` exports shows this DLL is meant to bundle contrib functionality, not just core zlib.
