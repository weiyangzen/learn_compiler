# Research: sources/mold/test/textrel.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/textrel.sh`
Purpose: verifies mold can produce a working non-PIE executable with text relocations where the system linker also succeeds. Important symbols/config: function pointer `fn` placed in `.text` initialized to `puts`; runtime hello-world should work under system linker and mold. Dependencies/integration: text-relocation compatibility baseline. Risks/study notes: skips if system-linked output itself fails.
