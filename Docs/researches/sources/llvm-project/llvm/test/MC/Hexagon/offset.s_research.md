# Research: sources/llvm-project/llvm/test/MC/Hexagon/offset.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/offset.s`
Simple symbol arithmetic test showing `.set sym_d, sym_a + 8` produces the expected `.text` symbol-table value. It depends on `llvm-objdump -t` and integrates as assembler expression evaluation coverage. Risk is minimal; it is a crisp symbol-offset sanity test.
