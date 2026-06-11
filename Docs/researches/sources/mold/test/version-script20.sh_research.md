# Research: sources/mold/test/version-script20.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script20.sh`
Purpose: verifies more specific later version-script node can override broader earlier glob for the same symbol. Important symbols/config: `VER1 { foo*; }; VER2 { foo_x; };`; `foo_x` gets `@@VER2`, others `@@VER1`. Dependencies/integration: version assignment precedence by specificity/order. Risks/study notes: pairs with the next test reversing order.
