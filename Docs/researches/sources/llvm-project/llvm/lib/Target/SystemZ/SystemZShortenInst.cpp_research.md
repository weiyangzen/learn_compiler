# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZShortenInst.cpp

Source group: `group-006597-f04aa3546c71`
Grouped report: `Docs/researches/groups/group-006597-f04aa3546c71_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZShortenInst.cpp`
Purpose: MachineFunction pass that rewrites already-selected SystemZ instructions into shorter encodings when register constraints and liveness allow.

Important symbols/configuration: `SystemZShortenInst` requires `NoVRegs`, runs backward per block, and uses `LiveRegUnits` to ensure shortening does not clobber live subregisters or CC state. Key helpers:
`shortenIIF` narrows `IILF`/`IIHF` into halfword-immediate loads if the other half of the `GR64` is dead.
`shortenOn0`, `shortenOn01`, `shortenOn001` check whether operands are encodable in 4-bit register fields.
`shortenOn001AddCC` additionally adds a dead implicit `CC` def.
`shortenFPConv` and `shortenFusedFPOp` rewrite vector-style FP forms into shorter scalar register encodings with operand reordering.
The main switch covers many `W*` FP/vector instructions, vector load/store narrowing, and a generic fallback via `SystemZ::getTwoOperandOpcode`.

Dependencies/integration: Uses `SystemZInstrInfo`, `SystemZRegisterInfo`, `SystemZMC` register helpers, machine pass infrastructure, and live-register analysis utilities. It sits after register allocation and depends on physical registers and ties being settled.

Risks: This pass mutates operand order, ties operands, and adds implicit defs; mistakes can corrupt machine semantics. It depends on exact operand layouts for each opcode family. The comment “For z13 we prefer LDE over LE” is embedded in a general pass, so architecture-specific profitability assumptions are easy to miss. The generic two-address conversion also masks shift immediates specially, which is another subtle target rule.

Study notes: This is a compact example of late MIR peephole optimization shaped by instruction encoding constraints rather than high-level semantics. The backward liveness walk is essential to understand why some shrink opportunities are legal only after RA.
