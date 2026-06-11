# Research: sources/llvm-project/llvm/test/MC/ARM/arm-movt-movw-range-pass.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-movt-movw-range-pass.s`
Purpose: positive companion to the previous file, proving nearby signed offsets on `movw/movt` do not trip range errors. Important config: same symbol `v` and triple, but `CHECK-NOT` asserts absence of `Relocation Not In Range`; integration role: guards against over-restrictive validation; study note: it tests the error path indirectly by ensuring no stderr match.
