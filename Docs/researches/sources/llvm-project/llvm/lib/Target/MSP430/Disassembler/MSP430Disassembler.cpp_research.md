# Research: sources/llvm-project/llvm/lib/Target/MSP430/Disassembler/MSP430Disassembler.cpp

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/Disassembler/MSP430Disassembler.cpp`
Implements byte-stream to `MCInst` decoding for MSP430 instruction formats I/II/CJ. Key logic includes register decoder tables, `DecodeCGImm`, `DecodeMemOperand`, address-mode classifiers (`DecodeSrcAddrMode*`, `DecodeDstAddrMode`), decoder-table selection, and format-specific `getInstruction*` methods. It depends on generated disassembler tables and MSP430 addressing-mode semantics; risks include manual word-count assembly, special-case constant-generator decoding, and format rejection paths that only skip one word on failure.
