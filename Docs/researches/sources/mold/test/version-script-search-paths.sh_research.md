# Research: sources/mold/test/version-script-search-paths.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script-search-paths.sh`
Purpose: checks `-version-script,a.ver` searches `-L` paths. Important symbols/config: `a.ver` stored under `$t/foo/bar`; shared object version info must include `ver_x`. Dependencies/integration: version-script file lookup via library search paths. Risks/study notes: uncommon but GNU-compatible convenience behavior.
