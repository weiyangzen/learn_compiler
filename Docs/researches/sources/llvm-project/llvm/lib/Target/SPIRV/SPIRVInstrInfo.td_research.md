# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrInfo.td

Source group: `group-006582-13cb0b060a31`
Grouped report: `Docs/researches/groups/group-006582-13cb0b060a31_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstrInfo.td`
- Purpose: the main TableGen source describing SPIR-V machine instructions, operand classes, pseudo ops, and many instruction-selection patterns.
- Important symbols/configuration:
  - Includes `SPIRVInstrFormats.td` and `SPIRVSymbolicOperands.td`.
  - Defines codegen-only pseudo `ASSIGN_TYPE` and maps it to `SPIRVISD::AssignType` via `GINodeEquiv`; this is key for carrying type info during instruction selection.
  - Reusable TableGen abstractions:
    - `BinOp`, `BinOpTyped`, `TernOpTyped`, `UnOp`, `SimpleOp`.
    - `BinOpTypedGen`, `TernOpTypedGen` multiclasses generate scalar/vector and int/float/pointer variants.
  - Declares a very broad opcode surface: types (`OpType*`), constants, memory, function calls, images, arithmetic, logical, control flow, atomics, subgroup/group ops, inline asm, cooperative matrix, many Intel/KHR/EXT/ALTERA extensions.
  - Some op records carry special properties such as `isTerminator`, `isBarrier`, `isBranch`, `isReturn`, `isCodeGenOnly`.
- Dependencies: TableGen instruction infrastructure plus symbolic operand enums from `SPIRVSymbolicOperands.td`.
- Integration role: drives generated instruction info, operand decoding, asm syntax, and a portion of instruction selection. It is the declarative ABI of what the backend knows how to represent.
- Risks:
  - Huge surface area means extension opcodes can drift from spec or from the emitter/validator logic in C++.
  - Some records intentionally diverge from spec-level operand types for codegen reasons, e.g. `OpExtInst` using `i32imm` for `$set`; downstream passes must know this.
  - Pseudo/type-carrying patterns like `ASSIGN_TYPE` are central to correctness; changes here can break registry/type propagation subtly.
- Study notes: start with `ASSIGN_TYPE`, typed multiclasses, and core op families (`OpType*`, constants, memory, function, control flow). Then correlate any specific opcode with `SPIRVInstrInfo.cpp` or `SPIRVISelLowering.cpp` to see how it is validated or rewritten.
