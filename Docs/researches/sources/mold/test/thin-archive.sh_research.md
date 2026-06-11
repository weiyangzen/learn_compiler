# Research: sources/mold/test/thin-archive.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/thin-archive.sh`
Purpose: tests tracing and extraction from thin archives, including relative and absolute member paths. Important symbols/config: thin archive contains long filename, `b.o`, and absolute-path `c.o`; `--trace` output must mention members, runtime prints `15`. Dependencies/integration: thin-archive path resolution/trace formatting. Risks/study notes: complements normal static-archive coverage.
