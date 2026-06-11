# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoV.td

Source group: `group-006568-fc029d59e0d8`
Grouped report: `Docs/researches/groups/group-006568-fc029d59e0d8_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoV.td`
This is the main TableGen definition file for the RISC-V `V` vector extension. It is broad in scope: operand parsing/printing, vector-specific scheduling abstractions, instruction templates, large multiclass families, concrete instruction defs, aliases, metadata tables for memory ops, and includes for pseudo/pattern extensions.

Important symbols/configuration:
- Operand classes: `VTypeIAsmOperand`/`VTypeIOp10`/`VTypeIOp11` parse and print `vtypei`; `VMaskOp` and `VMaskCarryInOp` encode optional mask `v0.t` versus mandatory carry-in `v0`.
- Vector immediates include `simm5`, `simm5_plus1`, and `simm5_plus1_nonzero`, which support compare pseudo expansion and signed immediate forms.
- Scheduling infrastructure is unusually rich. `SchedCommon` computes read/write resource lists based on instruction naming conventions (`_MASK`, `_TIED`), masking, passthru behavior, LMUL/SEW, and special cases. The many `Sched*` subclasses and memory schedulers (`VLESched`, `VLSSched`, `VLXSEGSched`, etc.) make scheduling a first-class concern.
- Instruction template layer is extensive: load/store classes (`VUnitStrideLoad`, `VIndexedStore`, segment variants), ALU forms (`VALUVV`, `VALUVX`, `VALUVI`, masked/no-mask variants), MAC forms, unary-vs2 forms, and many multiclasses (`VALU_IV_V_X_I`, `VMAC_FV_V_F`, `VCMP_IV_V_X_I`, `VGTR_IV_V_X_I`, etc.).
- Concrete defs span `vset*`, all major vector memory modes, integer and floating-point arithmetic, widening/narrowing operations, reductions, mask operations, scalar/vector moves, slide/gather/compress, and segment memory families.
- The file ends by including `RISCVInstrInfoVPseudos.td`, `RISCVInstrInfoZvfbf.td`, `RISCVInstrInfoVVLPatterns.td`, and `RISCVInstrInfoVSDPatterns.td`, so this is a central hub rather than a complete standalone description.

Dependencies/integration role:
- Depends on many base classes and enums not shown here: `RVInstV*`, `RISCVWidth`, `RISCVMOP`, vector register classes (`VR`, `VRM2`, `VRM4`, `VRM8`, `VMV0`), scheduler resources, and global special registers like `VL`, `VTYPE`, `FRM`.
- Integrates MC parsing/printing, scheduler modeling, alias behavior, semantic constraints (`VS1VS2Constraint`, `DestEEW`, `ReadsPastVL`, `ElementsDependOn`), and downstream codegen through included pseudo/pattern files.
- `RISCVBaseVXMemOpTable` builds a metadata table keyed by base instruction for indexed vector memory ops; this is tooling/runtime integration beyond plain instruction defs.

Risks:
- The masking model is subtle. `vm`, optional `v0.t`, carry-in `v0`, passthru reads, and tied masked operands all affect encoding, scheduling, and legality.
- Early-clobber and overlap constraints (`WidenV`, `WidenW`, `SlideUp`, `Vrgather`, `Vcompress`, `WidenCvt`) are correctness-critical for legal register allocation.
- Scheduler derivation depends partly on naming conventions in `SchedCommon`; renaming or adding instruction variants without matching conventions could produce incorrect resource modeling.
- Many aliases invert operands or encode semantic shortcuts (`vneg`, `vnot`, `vfabs`, `vwcvt`, compare aliases). Canonical printing and accepted spelling can diverge.
- Segment/indexed load-store generation uses nested `foreach` blocks; coverage is systematic but easy to misread, especially around RV64-only indexed `e64` forms.

Study notes:
- The file is easiest to understand in layers: operand defs -> scheduling DSL -> instruction templates -> multiclasses -> concrete instruction families.
- For any mnemonic family, find the multiclass first; most instruction behavior comes from the template stack, not the final `defm`.
- `ElementsDependOn`, `DestEEW`, `VS1VS2Constraint`, and `ReadsPastVL` are high-signal fields for semantic legality and optimization behavior.
