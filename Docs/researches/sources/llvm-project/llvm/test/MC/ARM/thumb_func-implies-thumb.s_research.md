# Research: sources/llvm-project/llvm/test/MC/ARM/thumb_func-implies-thumb.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb_func-implies-thumb.s`
Purpose: tests directive semantics of `.thumb_func`, specifically when it switches mode implicitly and when the labeled form does not. Important symbols are `foo`, `bar`, and `baz`; the third case proves instructions emitted after plain `.thumb_func` are assembled in Thumb before the eventual label. Risk: this is parser/directive-state behavior, not symbol-table-only behavior.
