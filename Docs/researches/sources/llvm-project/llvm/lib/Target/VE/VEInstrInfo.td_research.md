# Research: sources/llvm-project/llvm/lib/Target/VE/VEInstrInfo.td

Source group: `group-006600-51f3a0cb113d`
Grouped report: `Docs/researches/groups/group-006600-51f3a0cb113d_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrInfo.td`

Primary TableGen source for VE instruction definitions, operands, DAG patterns, pseudo instructions, and many target-lowering rules. It defines both the instruction encoding surface and much of instruction selection behavior.

- Purpose and structure:
  - Declares immediate transforms (`ULO7`, `LO7`, `MIMM`, `LO32`, `HI32`, FP variants), condition-code transforms (`icond2cc`, `fcond2cc`, swapped forms), operand classes, addressing modes, SDNodes, TSFlag-related metadata consumers, multiclasses, concrete instruction families, pseudos, and scalar/vector pattern matches.
  - Includes `VEInstrFormats.td` first, then later `VEInstrVec.td`, `VEInstrIntrinsicVL.td`, `VEInstrPatternsVec.td`, `VVPInstrPatternsVec.td`.

- Important symbols/configuration:
  - Immediate model:
    - VE uses `simm7`, `uimm7`, `mimm`, and `simm32`; comments explain `mimm`’s special sequential-bit encoding and FP-immediate reuse.
    - `ORim`, `LEAzii`, `LEASL*` are intentionally marked as move-immediate style instructions (`isMoveImm = 1`) to enable later folding/rematerialization.
  - Condition code and rounding mode constants:
    - `CC_*` values and `RD_*` values must stay synchronized with backend enums/decoders.
  - Addressing:
    - Defines ASX/AS operand families (`MEMrri`, `MEMrii`, `MEMzri`, `MEMzii`, plus AS/RRM/HM variants) and complex patterns `ADDR*`.
  - Instruction multiclasses:
    - `RRm`, `RRNCm`, `RRFm`, `RRIm`, `RRCMOVm`, `BCRm`, `BCm`, `LOADm`, `STOREm`, `RRCASm`, etc. factor the VE ISA heavily; many opcode families are generated from these.
  - Concrete instruction groups visible here:
    - scalar loads/stores, `LEA`, atomics/CAS, fences, integer arithmetic, logical ops, shifts, FP arithmetic/conversions, branches/calls/returns, communication-register ops, host-memory ops.
  - Pseudos:
    - `LDQrii`, `STQrii`, `GETGOT`, `GETFUNPLT`, `GETTLSADDR`, `ADJCALLSTACKDOWN/UP`, `EXTEND_STACK`, `EXTEND_STACK_GUARD`, `GETSTACKTOP`, and SJLJ EH pseudos.
  - Pattern coverage:
    - immediate materialization, address construction with `VEhi`/`VElo`, scalar casts/extensions, extload/truncstore/atomic lowering, `brcc`, `setcc`, generic `cmov`, bitcasts, and vector-specific includes.

- Dependencies and integration role:
  - This file is the declarative core consumed by TableGen to generate `VEGenInstrInfo` and related descriptors used by the C++ backend.
  - The C++ `VEInstrInfo.cpp` logic depends directly on opcode naming conventions produced here, especially branch family names (`BRCFLrr`, `BRCFLa_t`, etc.), move-immediate flags, pseudo op names, and register-class distinctions.
  - Several decoder/parser/print method names (`DecodeSIMM7`, `parseMImmOperand`, `printMemASXOperand`, `DecodeBranchCondition`, etc.) imply coupling to assembler/disassembler support outside this prompt.

- Risks / edge cases visible here:
  - Many enum/value sync requirements are comment-documented rather than mechanically enforced: `CC_*`, `RD_*`, and TSFlags must match C++ enums/format definitions.
  - Opcode-family naming is relied on by C++ helper logic; renaming generated defs would break branch analysis or pseudo expansion.
  - Some comments note incomplete or specialized behavior, such as rare usefulness of FP immediates and custom lowering for stack growth/TLS/PIC.
  - One visible truncstore pattern maps `truncstorei32` zii to `ST1Bzii`; if intentional it is non-obvious and worth verifying during deeper study because neighboring patterns use `STL*`.
  - Extensive use of `Pseudo` plus post-RA/custom inserter hooks means not all semantics are visible in this file alone.

- Study notes:
  - Read top-down once for the operand/immediate model, then jump to multiclasses; most concrete instructions are concise instantiations of those templates.
  - For branch/cmov/fold-immediate behavior, compare these generated opcode families against `VEInstrInfo.cpp`.
  - The best “mental model” split is: TableGen handles encoding/pattern selection, while later C++ hooks finish CFG-sensitive, ABI-sensitive, and post-RA expansions.
