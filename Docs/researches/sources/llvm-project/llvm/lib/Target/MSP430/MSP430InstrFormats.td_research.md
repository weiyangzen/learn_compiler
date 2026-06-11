# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430InstrFormats.td

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430InstrFormats.td`
Defines the binary instruction-format classes and addressing-mode encodings used by the ISA description: double-operand, single-operand, conditional-jump, and pseudo forms. This is effectively the bitfield schema for MSP430 instructions, so encoder/decoder/printer correctness all depend on these layouts staying synchronized with code-emitter logic.
