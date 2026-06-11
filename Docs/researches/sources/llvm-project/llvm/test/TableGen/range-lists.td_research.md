# Research: sources/llvm-project/llvm/test/TableGen/range-lists.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/range-lists.td`
Purpose: tests range syntax in bit slices, list slices, and `foreach`, including deprecated hyphen syntax and newer `...`. Important symbols are records like `bit_range_hyphen`, `list_range_dotdotdot`, and generated `eachrec#i#j`; integration is parser support for range pieces plus evaluator behavior. Risks/study notes: this locks down syntax compatibility and equivalence between old and new range spellings.
