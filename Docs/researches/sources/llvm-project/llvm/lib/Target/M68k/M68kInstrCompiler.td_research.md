# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kInstrCompiler.td

Source group: `group-006526-2b570c5f78d1`
Grouped report: `Docs/researches/groups/group-006526-2b570c5f78d1_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrCompiler.td`
- Purpose: compiler-only pseudos and selection patterns that glue target DAG nodes to simpler machine instructions or later custom expansion.
- Important symbols/configuration: wrapper-node patterns for `MxWrapper`/`MxWrapperPC`; `CMOV*` pseudos with `usesCustomInserter = 1`; `ADJCALLSTACKDOWN/UP`; tail-call pseudos `TCRETURN*`/`TAILJMP*`; and segmented-stack pseudo `SALLOCA`.
- Dependencies: depends on target DAG nodes emitted by lowering (`MxCmov`, `MxCallSeqStart`, `MxTCRet`, `MxSegAlloca`) plus move/add instructions from other `.td` files. Tail-call patterns are gated by `IsNotPIC` or address form.
- Integration role: this is the handoff point between custom lowering and later machine-level expansion. `CMOV` is expanded by `EmitLoweredSelect`, call-sequence pseudos frame the stack protocol, and wrapper nodes make symbol addresses selectable as ordinary move/lea/add instructions.
- Risks: PIC tail-call support is explicitly limited; `SALLOCA` depends on a custom inserter path that is unreachable for segmented stacks in the lowering implementation shown. Wrapper patterns are central for symbol materialization, so relocation-mode mismatches would surface here.
- Study notes: read this file after understanding the custom nodes created in `M68kISelLowering.cpp`; most of the names line up directly.
