# Research: sources/mold/test/large-alignment.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/large-alignment.sh`
Purpose: same large-alignment runtime regression for an executable. Important symbols/config: aligned `.hello`/`.world` function sections, runtime prints “Hello world”. Dependencies/integration: ensures oversized alignment does not make executable unrunnable. Risks/study notes: comments note kernel may ignore exact alignment, so runtime success is the main criterion.
