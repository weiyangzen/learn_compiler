# Research: sources/mold/test/arch-x86_64-z-rewrite-endbr3.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-z-rewrite-endbr3.sh`
Runtime validation of rewritten ENDBR under Intel SDE CET emulation. The binary linked with `-z rewrite-endbr` must still execute under CET enforcement, so the rewrite must preserve required entry points.
