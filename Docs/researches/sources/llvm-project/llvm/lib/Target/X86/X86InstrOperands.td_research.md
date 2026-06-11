# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrOperands.td

Source group: `group-006624-aad0781c88fd`
Grouped report: `Docs/researches/groups/group-006624-aad0781c88fd_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrOperands.td`
- Purpose: defines X86 operand classes, especially the nontrivial memory-addressing forms and immediate parser classes used throughout the backend.
- Important symbols/configuration:
  - Address register classes: `x86_ptr_rc`, `ptr_rc_nosp`, `ptr_rc_norex`, tailcall-specific pointer classes.
  - `X86MemOperand` is the central abstraction; its `MIOperandInfo` layout is `(base, scale, index, disp, segment)`.
  - Concrete memory operands cover normal scalar/vector widths (`i8mem`..`i512mem`, `f16mem`..`f512mem`), gather/scatter vector-memory forms (`vx32mem`, `vy64mem`, `vz32mem`), special NOREX and tailcall memory types, source/destination index operands, and absolute-offset memory operands.
  - Branch target operands model PC-relative immediates (`i8imm_brtarget`, `i32imm_brtarget`, etc.).
  - Immediate parsing types are carefully split into sign-extended and unsigned classes (`i16i8imm`, `i32i8imm`, `i64i32imm`, `u4imm`, `u8imm`, `i32u6imm`, `i64u8imm`).
  - Other notable operands: `ccode`, `AVX512RC`, `lea64mem`, and AVX-512 mask-pair register operands.
- Dependencies: register classes/HwModes, asm parser/render hooks (`addMemOperands`, `addSrcIdxOperands`, `addMemOffsOperands`, etc.), and target-specific register operands like `SEGMENT_REG`.
- Integration role: this file is the shared operand ABI for all instruction definitions in the X86 backend; the generated operand numbering is consumed directly by C++ helpers such as `isLeaMem` and memory-folding logic.
- Risks:
  - Operand layout stability matters: changing `MIOperandInfo` ordering breaks C++ code that assumes fixed indices.
  - Specialized forms (`*_NOREX`, tailcall memory classes, mode-specific offset forms) encode policy, not just syntax; using the wrong operand type can force illegal prefixes or late-pass scheduling problems.
  - Parser classes accept some intentionally broad syntactic ranges (for sign-extension); correctness relies on later semantic validation too.
- Study notes: memorize the memory tuple shapes and the distinction between normal mem operands, src/dst index operands, and absolute-offset operands; much of the backend’s special-case logic hangs off those shapes.
