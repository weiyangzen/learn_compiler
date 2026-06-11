# Research: sources/mold/test/many-input-sections2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/many-input-sections2.sh`
Purpose: stress test relocatable linking with 100,000 named sections and symbols. Important symbols/config: source also defines absolute `foo = 0x1000`; resulting relocatable object must retain `.data.100000`, symbol `x100000`, `ABS foo`, and not misclassify `x68966` as ABS. Dependencies/integration: relocatable section/symbol indexing stress. Risks/study notes: catches off-by-one/index-classification bugs.
