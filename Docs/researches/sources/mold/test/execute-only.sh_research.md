# Research: sources/mold/test/execute-only.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/execute-only.sh`
Purpose: checks `--execute-only` can produce a runnable binary with execute-only load segments. Important symbols/config: simple `printf` program; `readelf --segments` must show an executable `LOAD` segment without read/write flags. Dependencies/integration: multiple arch skips where text/data/ABI rules conflict. Risks/study notes: execute-only is highly target-specific.
