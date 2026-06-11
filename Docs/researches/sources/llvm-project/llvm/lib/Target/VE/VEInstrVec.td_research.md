# Research: sources/llvm-project/llvm/lib/Target/VE/VEInstrVec.td

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrVec.td`
- Purpose: main TableGen definition file for VE vector ISA coverage, including spill/restore pseudos, VM512 adaptation pseudos, core vector loads/stores/gathers/scatters, arithmetic/logical/FP/reduction/control instructions, and mask ops.
- Important symbols/configuration: `LDVMrii`/`STVMrii` and `LDVM512rii`/`STVM512rii` are spill/load pseudos; multiclasses like `VLDm`, `VSTm`, `VGTm`, `RVm`, `RVDIVm`, `RVMKm` generate large instruction families; flags such as `Uses = [VL]`, `VE_VLIndex`, `VE_VLInUse`, `VE_VLWithMask`, `isCodeGenOnly`, and `Constraints = "$vx = $base"` encode VL/masking semantics and update-in-place forms.
- Dependencies/integration: relies on base instruction classes like `RVM`, `RV`, `RR`, operand classes like `I64`, `V64`, `VM`, `VM512`, and custom encoding control bits (`cx`, `cx2`, `cs`, `cs2`, `vc`, `cy`, `cz`). It is the source for generated VE instruction enums, encodings, asm names, and pattern-visible instruction names consumed by C++ lowering and pattern files.
- Risks/study notes: heavy multiclass/meta-programming hides concrete opcode expansion; many `MnemonicAlias` definitions mean textual mnemonics do not map 1:1 to canonical instruction defs; VM512 support is partly pseudo/codegen-only, so follow-up study should trace how these pseudos are expanded in register/frame lowering.
