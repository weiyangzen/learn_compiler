# Research: sources/mold/test/arch-x86_64-preinit-array.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-preinit-array.sh`
Checks `.preinit_array` execution ordering relative to init and fini. Runtime must print `preinit init fini`, covering special array section handling.
