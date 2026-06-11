# Research: sources/mold/test/wrap-lto.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/wrap-lto.sh`
Purpose: tests `-wrap` with LTO objects, including `__wrap_foo` and `__real_foo`. Important symbols/config: shared `a.so` defines `foo`, LTO object `b.o` defines `__wrap_foo`, `c.o` calls `__real_foo`; outputs should be `foo`, `wrap_foo`, and `foo` across variants. Dependencies/integration: symbol wrapping through LTO plugin. Risks/study notes: important because wrapping can interact badly with optimization/internalization.
