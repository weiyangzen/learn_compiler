# Research: sources/llvm-project/llvm/test/MC/ARM/invalid-hint-thumb.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/invalid-hint-thumb.s`
Purpose: Thumb-mode counterpart to the ARM hint test, showing multiple matcher candidates produce multiple notes. Important symbols are the same two invalid `hint` immediates; note the FIXME about operand subclassing. Integration role is matcher behavior in Thumb, highlighting current diagnostic duplication risk.
