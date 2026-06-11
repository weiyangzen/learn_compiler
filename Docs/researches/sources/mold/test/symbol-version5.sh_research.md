# Research: sources/mold/test/symbol-version5.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/symbol-version5.sh`
Purpose: checks a reference to `foo@VERSION` can bind across two libraries where one has plain `foo` and one has versioned `foo@@VERSION`. Important symbols/config: `libfoo.so` plain `foo`, `libbar.so` versioned `foo`, consumer references `foo@VERSION`; link succeeds. Dependencies/integration: version selection in presence of multiple providers. Risks/study notes: interesting negative/positive ambiguity case.
