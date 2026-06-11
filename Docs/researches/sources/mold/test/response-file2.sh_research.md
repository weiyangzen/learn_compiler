# Research: sources/mold/test/response-file2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/response-file2.sh`
Purpose: checks nested response-file expansion. Important symbols/config: `rsp2` contains `@rsp1`, where `rsp1` names `b.o`; link should succeed. Dependencies/integration: recursive response parsing. Risks/study notes: guards against one-level-only expansion.
