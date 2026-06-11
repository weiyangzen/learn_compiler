# Research: sources/mold/third-party/zstd/contrib/premake/premake4.lua

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/premake/premake4.lua`
- Purpose: minimal example showing how to consume `zstd.lua` from GENie/premake.
- Important symbols/deps: `dofile('zstd.lua')`, defines solution `example`, configs `Debug/Release`, and calls `project_zstd('../../lib/')`.
- Risks/study notes: no project-specific knobs here; it is a tiny integration sample. Actual build behavior lives in `zstd.lua`.
