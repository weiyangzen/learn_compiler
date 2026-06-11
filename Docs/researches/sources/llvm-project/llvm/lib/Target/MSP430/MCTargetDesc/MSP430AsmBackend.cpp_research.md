# Research: sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430AsmBackend.cpp

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430AsmBackend.cpp`
Assembler backend for MSP430 fixups and NOP emission. Important pieces are fixup-kind metadata in `getFixupKindInfo`, `adjustFixupValue` for 10-bit PC-relative jumps, `applyFixup`, and `writeNopData` emitting the canonical `mov #0, r3` nop. Study risk is concentrated in fixup math: PC-relative jumps are word-based and PC-biased, so off-by-one/alignment errors would directly corrupt assembled branches.
