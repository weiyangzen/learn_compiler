# Research: sources/mold/test/whole-archive.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/whole-archive.sh`
Purpose: baseline `--whole-archive` behavior on a static archive in a freestanding link. Important symbols/config: archive has `fn1/fn2`; ordinary link omits both, `--whole-archive` includes both, then `--no-whole-archive` before archive reverts to omission. Dependencies/integration: archive extraction policy and state toggling. Risks/study notes: classic linker semantics.
