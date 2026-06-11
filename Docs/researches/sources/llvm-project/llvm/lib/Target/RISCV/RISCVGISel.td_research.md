# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVGISel.td

Source group: `group-006563-b5ebb9534e34`
Grouped report: `Docs/researches/groups/group-006563-b5ebb9534e34_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVGISel.td`
- Purpose: provides GlobalISel/TableGen pattern coverage for RISC-V, especially immediate predicates and setcc/load/store lowering patterns that are not emitted directly by generic GlobalISel.
- Important symbols/config:
  - Immediate predicates: `simm12Plus1`, `simm12Plus1i32`, `simm12Minus1Nonzero`, `simm12Minus1NonzeroNonNeg1`.
  - Immediate transform helpers: DAG `ImmPlus1` and GI renderer `GIImmPlus1`.
  - `PtrVT` abstracts pointer type by hardware mode for pointer-comparison patterns.
  - Pattern blocks lower pointer and integer `setcc` forms into `SLTI(U)`, `SLT(U)`, `XOR`, `XORI`, and `ADDI` sequences.
  - Load/store patterns are split by `IsRV32` (`LW`/`SW`) vs `IsRV64` (`LD`/`SD`).
  - RV64-only extra pattern maps sign-extended i32 add into `ADDIW`.
- Dependencies visible here:
  - Includes `RISCV.td` and `RISCVCombine.td`.
  - Uses standard TableGen `Pat`, `ImmLeaf`, `SDNodeXForm`, `GICustomOperandRenderer`, `GISDNodeXFormEquiv`, and predicate machinery.
- Integration role:
  - Feeds generated GlobalISel matcher/selector tables for RISC-V. This is part of instruction selection rather than PEI, but it encodes target-legal idioms for compares, pointer semantics, and simple memory ops.
- Risks / tricky areas:
  - The comment on `simm12Minus1Nonzero` notes a missing single-use check for derived immediates; this is an explicit correctness/quality gap.
  - Immediate-range off-by-one handling is deliberate here; these predicates are easy to misunderstand because they are shaped around transformed comparisons rather than raw ISA encodings.
- Study notes:
  - Read each compare family as algebraic lowering, not direct opcode mapping.
  - `ImmPlus1` and the `Minus1` predicate names are paired; understanding them explains the `setgt`/`setule` rewrites.
