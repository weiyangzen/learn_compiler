# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrShiftRotate.td

Source group: `group-006625-4f40bb393092`
Grouped report: `Docs/researches/groups/group-006625-4f40bb393092_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrShiftRotate.td`
- Purpose: central definition site for scalar shift/rotate instructions, their NDD/EVEX/NF variants, selection DAG patterns, and BMI2 non-destructive alternatives.
- Important symbols/config: `ShiftRotate` and `ShiftRotate_NF` multiclasses generate `SHL/SHR/SAR/ROL/ROR/RCL/RCR` families across register, memory, imm8, `CL`, one-bit, NDD, EVEX, and NF forms. `Shlrd*` classes and `Shlrd` multiclass generate `SHLD`/`SHRD`. BMI2 support is added via `RORX`, `SARX`, `SHRX`, `SHLX`.
- Dependencies: heavily depends on utility templates from `X86InstrUtils.td` such as `BinOpRI8U_R`, `UnaryOpR_RF`, `BinOpRC_R`, `BinOpMC_M`, `NDD`, `NF`, `PL`, plus scheduling resources like `WriteShift`, `WriteRotate`, `WriteSHDrri`.
- Integration role: this file is a major instruction-family generator. It encodes legality/predicates (`HasNDD`, `In64BitMode`, `HasBMI2`, `HasEGPR`), selection patterns for rotates by constants, load/store fold variants, and performance-driven pseudos like `SHLDROT*`.
- Risks: the file contains multiple assembler ambiguity workarounds (`DisassembleOnly` on `8r1_ND` and `8r1_NF_ND`) because `shlb %cl, %al` collides syntactically with a one-bit form. That means codegen/disassembly support is asymmetric and easy to regress. Pattern priority via `AddedComplexity` and predicate partitioning is also delicate.
- Study notes: start with `ShiftRotate`, then `ShiftRotate_NF`, then `Shlrd`, then the BMI2 section. The NDD convention here is a good concrete example of how EVEX-promoted scalar integer instructions are threaded through legacy instruction families.
