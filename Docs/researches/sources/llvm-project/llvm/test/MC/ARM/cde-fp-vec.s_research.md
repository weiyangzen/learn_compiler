# Research: sources/llvm-project/llvm/test/MC/ARM/cde-fp-vec.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/cde-fp-vec.s`
- Purpose: CDE floating-point/vector instruction coverage across FP-only and MVE-capable configurations, including invalid IT-block use.
- Important symbols/config: multiple `RUN` modes (`+fp-armv8`, `+fp-armv8d16sp`, `+mve`, `+cdecp0/+cdecp1`); tests `vcx1/2/3` and `a` variants on `s`, `d`, and `q` registers; `CHECK-MVE` versus `ERROR-FP`/`ERROR-MVE`.
- Dependencies/integration: exercises CDE extension matching, register-class gating, immediate range checks, and predicability rules under Thumbv8M/Thumbv8.1M.
- Risks/study notes: one file covers several orthogonal axes, so failures can come from feature selection, predication, or operand class; the split prefixes are key to reading it correctly.
