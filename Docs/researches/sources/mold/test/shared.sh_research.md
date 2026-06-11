# Research: sources/mold/test/shared.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/shared.sh`
Purpose: basic shared-library linking semantics: unresolved dynsym exports, consumer resolution, and omission of unused DSO-local symbols from executable symtab. Important symbols/config: DSO defines `fn1` and `fn3`, leaves `fn2` undefined; executable defines `fn2`, calls `fn1`, runtime prints hello, and final exe should not expose `fn3`. Dependencies/integration: classic DSO/exe interplay. Risks/study notes: good introductory shared-link test.
