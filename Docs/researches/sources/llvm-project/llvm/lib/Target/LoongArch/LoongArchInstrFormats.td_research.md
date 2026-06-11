# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchInstrFormats.td

Source group: `group-006522-b03a5e8ec4c5`
Grouped report: `Docs/researches/groups/group-006522-b03a5e8ec4c5_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchInstrFormats.td`
- Purpose: defines the base TableGen instruction encoding formats for scalar LoongArch instructions.
- Important symbols:
  - `LAInst`: common base for all LoongArch instructions; sets namespace, fixed size `4`, asm string construction, pattern attachment, and two TSFlags bits: `IsSubjectToAMORdConstraint` and `IsAMCAS`.
  - `Pseudo`: common base for codegen-only pseudos.
  - `deriveInsnMnemonic`: normalizes record names into asm mnemonics by lowercasing and converting `_`/`__`.
  - Format classes: `Fmt2R`, `Fmt3R`, `Fmt3RI2`, `Fmt2RI12`, `Fmt1RI20`, `FmtI26`, `FmtBSTR_*`, `FmtCSR`, `FmtCSRXCHG`, `FmtPRELD`, `FmtUD`, etc.
- Dependencies/configuration:
  - Relies on TableGen `Instruction` semantics and on consumers in `LoongArchInstrInfo.td`.
  - Some formats bake in decoder behavior, e.g. `FmtUD` sets `DecoderMethod = "DecodeAMOrUDInstruction"`.
- Integration role: these classes are the bitfield templates used by higher-level instruction defs. They centralize opcode layout rules so instruction definitions only specify operands, asm syntax, and patterns.
- Risks:
  - Encoding fields are handwritten bit slices; mistakes here silently corrupt MC encoding/decoding across many instructions.
  - TSFlags bit positions are hardcoded numerically in `LAInst`; adding more flags elsewhere must stay consistent with generated/consumer code.
  - Special formats like `Fmt1RI21`/`FmtI26` split immediates across noncontiguous fields, which are common sources of relocation/decoder bugs.
- Study notes:
  - Start from `LAInst`, then skim format families by operand count/immediate width.
  - Cross-check any instruction def in `LoongArchInstrInfo.td` back to its format here to understand exact encoding shape.
