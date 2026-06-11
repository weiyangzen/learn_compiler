# Research: sources/llvm-project/llvm/test/MC/COFF/seh-section.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/seh-section.s`
Purpose: ensures functions placed in different custom executable sections each get their own `.xdata` payload. Important functions are `foo` in `.text$foo`, `bar` in `.mytext`, and `baz` in `.text`; integration is mapping SEH metadata to the owning code section, with risk around collapsing unwind info from distinct code sections.
