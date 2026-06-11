# Research: sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_shift.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_shift.s`
Round-trip test for XTYPE/SHIFT scalar and vector shift/rotate-like forms with immediate and register operands. Key forms are `asr/lsr/asl/lsl`, logical/accumulate fused shift patterns, `addasl`, rounded/saturating shifts, and vector `vasr/vasl/vlsr/vlsl` plus pack forms; it integrates as coverage for many operand-shape variants. Risk is dense suffix and packet-form combinations; study by immediate vs register shifts first, then vector halfword/word forms.
