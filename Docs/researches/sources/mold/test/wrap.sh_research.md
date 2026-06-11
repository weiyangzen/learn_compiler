# Research: sources/mold/test/wrap.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/wrap.sh`
Purpose: non-LTO baseline for `-wrap`. Important symbols/config: same `foo`/`__wrap_foo`/`__real_foo` structure as LTO test; outputs validate default, wrapped, and real-call paths. Dependencies/integration: core symbol wrapping semantics. Risks/study notes: direct comparison point for `wrap-lto.sh`.
