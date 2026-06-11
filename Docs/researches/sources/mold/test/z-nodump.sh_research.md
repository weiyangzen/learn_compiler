# Research: sources/mold/test/z-nodump.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-nodump.sh`
Purpose: verifies `-z nodump` sets the `NODUMP` dynamic flag on DSOs. Important symbols/config: baseline shared object lacks flag; flagged build includes it. Dependencies/integration: metadata toggle coverage. Risks/study notes: small but loader-policy relevant.
