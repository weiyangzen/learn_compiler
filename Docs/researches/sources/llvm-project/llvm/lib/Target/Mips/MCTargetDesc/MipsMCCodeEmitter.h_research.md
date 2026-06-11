# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCCodeEmitter.h

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCCodeEmitter.h`
- Declares `MipsMCCodeEmitter`, its endianness/context state, and the large helper surface used by TableGen-generated encoder code.
- Public methods expose operand encoders for standard MIPS, microMIPS, branch/jump variants, memory encodings, register lists, special immediates, and expression/fixup lowering.
- Private helper `LowerCompactBranch()` documents that some branch legality is normalized just before encoding.
- Integration role: interface boundary between generated binary encoders and handwritten MIPS relocation/immediate logic.
- Study note: this header doubles as an index of all custom encoder methods referenced from TableGen.
