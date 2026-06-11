# Research: sources/mold/test/depaudit2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/depaudit2.sh`
Purpose: checks audit info propagates from a shared object and combines with link-time `--depaudit`. Important symbols/config: `a.so` defines `la_version`, `b.so` linked with `--audit=$t/a.so`, executables inspect resulting audit library strings. Dependencies/integration: tests DT_AUDIT/DT_DEPAUDIT interaction across DSO/exe boundaries. Risks/study notes: runtime behavior is not exercised; only metadata composition.
