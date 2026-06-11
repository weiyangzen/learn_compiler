# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfo.td

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCRegisterInfo.td`
- Purpose: Primary TableGen definition of the PPC register file, subregister indices, register classes, register operands, and memory/predicate operand forms.
- Key symbols/config: subregs like `sub_lt`, `sub_vsx0`, `sub_pair0`; register classes `GPRC`, `G8RC`, `VRRC`, `VSRC`, `CRBITRC`, `CRRC`, `G8pRC`; special pseudo-registers `ZERO/ZERO8`, `FP/FP8`, `BP/BP8`, `RM`.
- Register modeling: Defines GPR/GP8/FPR/VF/VR/VSRL/CR/CRBIT/VSR pairs/GP8 pairs with Dwarf numbers, aliases, and subregister relationships. Includes `PPCRegisterInfoMMA.td` and `PPCRegisterInfoDMR.td` to extend the file with MMA/DMR registers.
- Allocation-order behavior: Several classes embed alt orders for ELFv2/AIX or R0-exclusion semantics; `CRBITRC`/`CRRC` use `AltOrderSelect` tied to `PPCFunctionInfo::isNonVolatileCRDisabled()`.
- Operand layer: Defines parser-facing `RegisterOperand`s for each register class plus memory operands (`memri`, `memrr`, `memri34`, etc.) and predicate operand `pred`.
- Dependencies: `PPCOperands.td`, `PPCRegisterClasses.td`, and later-included MMA/DMR fragments.
- Integration role: Major source for generated register/operand metadata consumed by instruction definitions, asm parser/printer, register allocator, and `PPCGenRegisterInfo`.
- Risks/study notes: Many C++ paths in `PPCRegisterInfo.cpp` assume exact class names, register numbering, and subreg topology from this file. Operand parser classes are coupled to assembler predicate methods.
