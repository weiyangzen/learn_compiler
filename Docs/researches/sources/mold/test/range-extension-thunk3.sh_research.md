# Research: sources/mold/test/range-extension-thunk3.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/range-extension-thunk3.sh`
Purpose: scale test for many PLT/call relocations into a huge shared library. Important symbols/config: DSO defines 10,000 functions, executable calls all 10,000. Dependencies/integration: high-volume thunk/PLT range handling. Risks/study notes: less explicit than the custom-address thunk tests but valuable for scale.
