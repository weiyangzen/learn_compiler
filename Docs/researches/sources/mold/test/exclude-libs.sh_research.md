# Research: sources/mold/test/exclude-libs.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/exclude-libs.sh`
Purpose: validates `-exclude-libs` hides archive-provided symbols from shared-object dynsym. Important symbols/config: archives `c.a`/`d.a` provide `foo`/`bar`, object `e.o` defines `baz`; different `-exclude-libs` forms progressively hide `foo`/`bar` while keeping `baz`. Dependencies/integration: tests export filtering by archive basename and `ALL`. Risks/study notes: important for controlling accidental ABI surface from static convenience libs.
