# Research: sources/systemtap/testsuite/systemtap.analysis/test_unused.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.analysis/test_unused.c`
- Minimal analysis fixture with two `noinline` functions, one returning a constant and one returning a parameter.
- Important symbols: `foo`, `bar`, `main`; `printf` keeps calls observable.
- Integration role: likely used to test unused-variable/return-value or basic symbol/DWARF analysis.
- Study note: `noinline` is the key anti-optimization control.
