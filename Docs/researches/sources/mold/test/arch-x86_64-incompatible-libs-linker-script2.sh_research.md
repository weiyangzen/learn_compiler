# Research: sources/mold/test/arch-x86_64-incompatible-libs-linker-script2.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-incompatible-libs-linker-script2.sh`
Similar compatibility test but for relocatable `ld -r` with `INPUT(a.o)` in a linker script and mixed 32/64-bit candidates. The goal is “no crash / picks compatible object,” protecting object-search logic.
