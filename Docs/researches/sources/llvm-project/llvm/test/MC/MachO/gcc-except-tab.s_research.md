# Research: sources/llvm-project/llvm/test/MC/MachO/gcc-except-tab.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/gcc-except-tab.s`
Purpose: checks assembly and object bytes for a small `__gcc_except_tab` using ULEB128 differences between local labels. Important labels are `Lexception0`, `Lttbase0`, `Lttbaseref0`, `Lcst_begin0`, and `Lcst_end0`. Study note: this is legacy exception-table encoding coverage rather than DWARF CFI.
