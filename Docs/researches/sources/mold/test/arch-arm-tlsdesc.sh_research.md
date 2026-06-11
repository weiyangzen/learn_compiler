# Research: sources/mold/test/arch-arm-tlsdesc.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-arm-tlsdesc.sh`
Large ARM TLSDESC regression matrix across ARM/Thumb codegen, relaxed/non-relaxed linking, distant sections, and shared-object use. It verifies both external and static TLS variables resolve correctly under GNU2 TLSDESC. This exercises TLS descriptor relocations, relaxation, and section-distance sensitivity.
