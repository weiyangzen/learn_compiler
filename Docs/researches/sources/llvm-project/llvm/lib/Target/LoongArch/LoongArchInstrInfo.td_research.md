# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchInstrInfo.td

Source group: `group-006522-b03a5e8ec4c5`
Grouped report: `Docs/researches/groups/group-006522-b03a5e8ec4c5_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchInstrInfo.td`
- Purpose: the main TableGen description of LoongArch DAG nodes, operands, instruction classes, scalar instructions, pseudo-instructions, selection patterns, aliases, atomics, privilege ops, and includes for FP/SIMD/LBT extensions.
- Important symbols/configuration:
  - Custom DAG nodes: call/tail/ret variants, select/branch condition nodes, 32-bit-on-64-bit arithmetic nodes, CRC, barriers, CSR/IOCSR ops, pair build/split, etc.
  - Operand/parsing layer: many `uimm*`/`simm*` operands with parser, encoder, and decoder methods; symbol operands like `bare_symbol` and `tprel_add_symbol`; custom asm classes such as `AtomicMemAsmOperand`.
  - SDNode transforms and pattern helpers: `to_fclass_mask`, `NegImm`, `LO12`, `HI16`, `AddiPair*`, `AlslSlliImm*`, `Bstrins*`, `IntCCtoBranchOpc`, complex patterns like `BaseAddr`, `AddrRegImm`, `shiftMaskGRLen`.
  - Instruction class templates: `ALU_*`, branch/load/store/atomic templates, LL/SC base classes, IOCSR classes.
  - Concrete instruction defs cover integer ALU, branches, loads/stores, atomics, CRC, cache/TLB/CSR/IOCSR, prefetch, traps, calls/tails, address macros, FP CSR pseudos, and many pseudo ops for complex lowering.
  - Includes other format/info files: float, LSX, LASX, LVZ, LBT.
- Dependencies/configuration:
  - Depends on format files included near the top (`LoongArchInstrFormats.td`, `LoongArchLASXInstrFormats.td`, etc.) and on constants declared in C++ headers (`LoongArch::FClassMask*`).
  - Heavily feature-gated with predicates like `IsLA32`, `IsLA64`, `Has32S`, `HasLAM_BH`, `HasLAMCAS`, `HasLaGlobalWithPcrel`, `HasBasicF`.
- Integration role:
  - This is the backend’s declarative center: MC encoding shape, asm syntax, selection DAG matching, pseudo expansion boundaries, and feature-conditioned ISA surface all meet here.
  - Many operations are handled partly declaratively and partly via custom inserters or C++ lowerers (`usesCustomInserter = true`, pseudo atomics/cmpxchg/select).
- Risks:
  - The file mixes real ISA defs, macro-assembler pseudos, and codegen-only pseudos; distinguishing them is essential when debugging assembler vs. codegen behavior.
  - Many patterns encode semantic shortcuts for profitability/legality, especially constant-add, multiply-by-constant, atomic ordering, and branch lowering. Small predicate mistakes can cause silent misselection.
  - Comments mention required sync points, e.g. atomic ordering numeric constants and `to_fclass_mask` dependence on backend masks.
  - There is heavy duplication across LA32/LA64 and feature subsets; regressions can be mode-specific.
- Study notes:
  - Best reading order: DAG nodes/operands -> instruction templates -> concrete integer/core ISA defs -> pseudo/call/address macros -> atomic patterns -> aliases/includes.
  - When debugging a selected instruction, trace: IR/DAG node -> `Pat`/`PatFrag` -> concrete instruction def -> format class in `LoongArchInstrFormats.td`.
  - The pseudo atomic and cmpxchg defs are especially important because they show where later custom expansion is expected instead of direct ISA emission.
