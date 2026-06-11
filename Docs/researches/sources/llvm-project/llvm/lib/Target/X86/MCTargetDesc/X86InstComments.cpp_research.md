# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86InstComments.cpp

Source group: `group-006612-6502ec9a3c48`
Grouped report: `Docs/researches/groups/group-006612-6502ec9a3c48_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86InstComments.cpp`
Purpose: implements verbose-asm comment generation for selected X86 `MCInst`s, mainly shuffles/permutations plus higher-level semantic comments for FMA, `vpternlog*`, and `fpclass*`.

Important symbols/configuration:
- Large macro layer (`CASE_*`) compresses opcode-family matching across SSE/AVX/AVX512/masked variants.
- Helpers `getVectorRegSize`, `getRegOperandNumElts`, `getRegName`, `printMasking`.
- Specialized printers: `printFMAComments`, `printPTERNLOGComments`, `printFPCLASSComments`.
- `TernlogFunctions[256]` maps imm8 truth tables to symbolic boolean expressions.
- Top-level `EmitAnyX86InstComments` decodes shuffle masks and prints `dest = src[...]` summaries.

Dependencies:
- `X86ATTInstPrinter::getRegisterName` for register text.
- `X86BaseInfo.h`/`X86MCTargetDesc.h` for opcode/TSFlags/register predicates.
- `X86ShuffleDecode.h` for all mask decoders (`DecodeBLENDMask`, `DecodeUNPCKLMask`, etc.).
- `MCInst`, `MCInstrInfo`, `MCInstrDesc` for operand layout and tied-operand metadata.

Integration role:
- Called by inst printers when `CommentStream` is enabled; purely presentation-side, not encoding/decoding logic.
- Bridges raw opcode families to human-readable algebra or lane-source comments.

Risks:
- Operand indexing is highly manual and varies by reg/mem/mask/broadcast form; easy to break when opcode forms evolve.
- Huge switch coverage is selective and hand-maintained; missing cases silently return `false`.
- `llvm_unreachable("Unknown vector reg!")` assumes only known vector classes reach helpers.

Study notes:
- Read the three specialized comment printers first; they are more semantic than the large shuffle switch.
- For shuffle cases, understand the convention: `ShuffleMask` entries refer to src1/src2 lanes, `SM_SentinelZero`, `SM_SentinelUndef`.
- The final print path canonicalizes equal `Src1Name == Src2Name` to improve span printing.
