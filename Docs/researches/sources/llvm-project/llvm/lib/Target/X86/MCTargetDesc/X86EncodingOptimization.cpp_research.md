# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86EncodingOptimization.cpp

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86EncodingOptimization.cpp`
- Purpose: implements MC-level encoding-size optimizations by rewriting opcodes/operands to shorter or otherwise preferred encodings.
- Important symbols: `optimizeInstFromVEX3ToVEX2`, `optimizeShiftRotateWithImmediateOne`, `optimizeVPCMPWithImmediateOneOrSix`, `optimizeMOVSX`, `optimizeINCDEC`, `optimizeMOV`, `optimizeToFixedRegisterOrShortImmediateForm`, and long/short-immediate opcode lookup helpers.
- Behavior highlights: can commute or rewrite VEX instructions to VEX2-friendly forms, fold immediates of `1` into dedicated shift/rotate opcodes, specialize vector compare immediates into mnemonic-specific opcodes, replace `movsx` with `cbw/cwde/cdqe`, use 1-byte `inc/dec` outside 64-bit mode, collapse accumulator-address forms, and choose short immediates when legal.
- Integration role: provides target-specific code-size optimization hooks likely used by encoding/emission paths before final bytes are produced.
- Risks/study notes: transformations are highly opcode-table-driven and mode-sensitive; some optimizations change operand order or opcode families, so any mismatch with descriptor semantics would silently change emitted code.
