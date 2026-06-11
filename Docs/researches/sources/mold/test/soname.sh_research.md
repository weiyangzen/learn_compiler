# Research: sources/mold/test/soname.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/soname.sh`
Purpose: checks `-soname` populates DSO SONAME only when requested. Important symbols/config: shared `b.so` first has no soname, then with `-soname,foo` has `Library soname: [foo]`. Dependencies/integration: DT_SONAME metadata baseline. Risks/study notes: simple but fundamental dynamic-link contract.
