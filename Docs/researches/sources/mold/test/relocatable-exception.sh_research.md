# Research: sources/mold/test/relocatable-exception.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/relocatable-exception.sh`
Purpose: checks C++ exception handling survives a relocatable link step. Important symbols/config: `foo()` throws/catches int, merged with `main` under `./mold --relocatable`, final executable runs. Dependencies/integration: unwind/EH metadata preservation through `-r`. Risks/study notes: target skips reflect problematic unwind environments.
