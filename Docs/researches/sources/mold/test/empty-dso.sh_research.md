# Research: sources/mold/test/empty-dso.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/empty-dso.sh`
Purpose: ensures linking a shared object from another shared object without referenced members still produces a DT_NEEDED edge. Important symbols/config: `b.so` from `a.o`, then `./mold -shared -o c.so b.so`; dynamic section must mention `/b.so`. Dependencies/integration: covers DSO-as-input handling. Risks/study notes: “empty” here means no object members extracted, not truly symbol-free.
