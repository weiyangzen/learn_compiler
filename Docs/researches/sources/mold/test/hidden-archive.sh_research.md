# Research: sources/mold/test/hidden-archive.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/hidden-archive.sh`
Purpose: checks a hidden undefined reference in an executable can bind to an archive member rather than a DSO definition. Important symbols/config: hidden `foo` declaration in `d.o`, shared `c.so` also defines `foo`, archive `b.a` defines `foo`; executable runs successfully. Dependencies/integration: resolution respects hidden visibility’s non-interposable semantics. Risks/study notes: ordering matters because the hidden ref should not resolve via the DSO.
