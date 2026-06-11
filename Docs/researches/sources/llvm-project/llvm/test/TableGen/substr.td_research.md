# Research: sources/llvm-project/llvm/test/TableGen/substr.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/substr.td`
Purpose: exercises `!substr` over full slices, bounded slices, empty results, computed indices, and error handling. Important symbols are `claim`, records `Rec1..Rec4`, class `C`, and `ERROR1` cases for bad types, out-of-range start, and negative length. Risks/study notes: this file is the best visible specification for substring bounds behavior, especially clamping long lengths but rejecting invalid starts and negative sizes.
