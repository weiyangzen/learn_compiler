# Research: sources/mold/test/main-in-dso.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/main-in-dso.sh`
Purpose: checks a DSO defining `main` can satisfy the executable entry expectation. Important symbols/config: shared `b.so` contains `main`, executable object is empty; both PIE and non-PIE consumers run and print hello. Dependencies/integration: unusual but valid symbol resolution path. Risks/study notes: skipped on PPC64 due to descriptor semantics.
