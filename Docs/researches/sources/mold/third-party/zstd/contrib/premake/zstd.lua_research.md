# Research: sources/mold/third-party/zstd/contrib/premake/zstd.lua

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/premake/zstd.lua`
- Purpose: premake helper that recreates the library Makefile’s source-selection behavior as a `project_zstd()` function.
- Important symbols/deps: parameters gate `compression`, `decompression`, `deprecated`, `dictbuilder`, `legacy`; sets up a `StaticLib` project, source globs, include paths, and defines `XXH_NAMESPACE=ZSTD_` and `ZSTD_LEGACY_SUPPORT=<n>`.
- Risks/study notes: feature toggles cascade, e.g. disabling compression also disables dictbuilder/deprecated, and disabling decompression zeroes legacy support. Legacy file selection is partial and version-indexed, so consumers need to understand the `legacy >= 8` mapping to `zstd_v0*` filenames.
