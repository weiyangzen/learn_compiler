# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/X86/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/X86/BUILD.gn`
Purpose: defines `LLVMX86CodeGen` and aggregate `group("X86")`. Key symbols: many TableGen products including asm matcher, calling conv, DAG/fast/global isel, fold tables, instruction mapping, register bank, SD node info, GISel combiners; sources cover extensive X86 lowering/peepholes/security hardening/AMX/tile config/vectorization helpers, plus GISel files. Dependencies: config, Analysis, CodeGen, AsmPrinter, GlobalISel, SelectionDAG, IR, IRPrinter, MC, Support, Target, TargetParser, CFGuard/Instrumentation/Scalar transforms. Integration: largest CPU backend with broad feature/security coverage. Risks/study: generated fold/mnemonic/mapping tables are especially central; backend surface is huge, so start with target machine, lowering, instr info, and one security-hardening pass family.
