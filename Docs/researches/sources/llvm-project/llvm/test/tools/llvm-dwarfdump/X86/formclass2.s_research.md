# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/formclass2.s

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/formclass2.s`
Purpose: checks that a large `DW_AT_data_member_location` encoded as a block expression is dumped as `DW_OP_plus_uconst 0x4000`. Important symbols are struct `e`, member `g`, the block1 encoding bytes under abbrev 5, and the large preceding array member that forces the offset. Dependencies are Darwin DWARF v2-style assembly and `llvm-dwarfdump -debug-info -name g`; integration role is form-class decoding for member offsets expressed as location expressions. Risk: brittle to exact expression pretty-printing, but useful for studying how non-constant member locations are represented.
