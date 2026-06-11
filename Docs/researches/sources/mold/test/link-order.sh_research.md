# Research: sources/mold/test/link-order.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/link-order.sh`
Purpose: checks `--as-needed` respects input order between shared and static libraries. Important symbols/config: both `libfoo.so` and `libfoo.a` exist; when `.so` appears before `.a`, exe keeps DT_NEEDED, reversed order resolves from archive and omits DT_NEEDED. Dependencies/integration: classic link-order semantics regression. Risks/study notes: useful study file for symbol resolution ordering.
