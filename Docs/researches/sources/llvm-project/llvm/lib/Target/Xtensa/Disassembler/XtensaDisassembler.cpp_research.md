# Research: sources/llvm-project/llvm/lib/Target/Xtensa/Disassembler/XtensaDisassembler.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/Disassembler/XtensaDisassembler.cpp`
Implements Xtensa byte-stream decoding into `MCInst`, including register-class decoders, many immediate/branch/call/memory operand decoders, and instruction-length selection. Important logic tries 16-bit density instructions first when `FeatureDensity` is enabled, then falls back to 24-bit core instructions; helper decoders also validate SR/UR access against feature bits with `Xtensa::checkRegister`. It depends on generated disassembler tables, MC decoder helpers, `XtensaMCTargetDesc`, and target feature bits, serving as the inverse of the MC code emitter. Risks/study notes: big-endian mode is explicitly unsupported; branch/call/L32R immediates have target-specific PC-relative adjustments that are easy to get wrong and worth cross-checking with the emitter/printer.
