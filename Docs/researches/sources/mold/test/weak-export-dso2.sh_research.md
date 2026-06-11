# Research: sources/mold/test/weak-export-dso2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/weak-export-dso2.sh`
Purpose: verifies a DSO that weakly references a symbol already provided by another linked DSO still records it as weak undefined, not strongly resolved. Important symbols/config: `b.so` defines `foo`, `d.so` contains weak `foo` reference in `main`; `readelf` on `d.so` should still show weak undefined `foo`. Dependencies/integration: DSO-to-DSO weak binding semantics. Risks/study notes: dynamic loader remains free to resolve at runtime.
