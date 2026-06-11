# Research: sources/mold/test/version-script21.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script21.sh`
Purpose: inverse precedence test with specific node first, broad glob second. Important symbols/config: `VER1 { foo_x; }; VER2 { foo*; };`; `foo_x` remains `@@VER1`, others `@@VER2`. Dependencies/integration: confirms first specific match sticks. Risks/study notes: together with previous file, clarifies rule ordering.
