# Research: sources/mold/test/version-script.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script.sh`
Purpose: baseline version-script behavior for a shared object. Important symbols/config: script `ver_x { global: *; };`; version info should contain base node `c.so` and version node `ver_x`. Dependencies/integration: core version-node emission. Risks/study notes: simplest positive case.
