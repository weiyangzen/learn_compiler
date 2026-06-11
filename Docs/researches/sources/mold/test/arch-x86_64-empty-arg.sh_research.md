# Research: sources/mold/test/arch-x86_64-empty-arg.sh

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/test/arch-x86_64-empty-arg.sh`
Negative parser test: invoking `mold -m elf_x86_64 ''` must report `cannot open :`. This covers empty positional-argument handling rather than silently ignoring it.
