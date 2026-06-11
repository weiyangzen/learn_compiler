# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kInstrArithmetic.td

Source group: `group-006526-2b570c5f78d1`
Grouped report: `Docs/researches/groups/group-006526-2b570c5f78d1_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrArithmetic.td`
- Purpose: TableGen description of integer arithmetic, compare, extend, div/mul, negate/not, and floating arithmetic instructions, plus a large amount of DAG pattern glue.
- Important symbols/configuration: core multiclasses are `MxBiArOp_DF`, `MxBiArOp_AF`, `MxBiArOp_RFF`, `MxCmp_*`, `MxDiMuOp*`, `MxExt`, `MxFUnaryOp`, and `MxFBinaryOp`. CCR-producing forms are modeled explicitly, and address-register arithmetic is split out because it does not produce CCR.
- Dependencies: relies on shared M68k TableGen infrastructure such as `MxType*`, `MxEncAddrMode_*`, `MxInst`, target SDNodes like `MxAdd`, `MxSub`, `MxSMul`, `MxUMul`, and architectural registers `CCR`, `FPS`, `FPC`. Floating-point instructions are gated by `AtLeastM68881` or `AtLeastM68040`.
- Integration role: these definitions are the machine-side realization of many custom DAG nodes emitted from `M68kISelLowering.cpp`, especially arithmetic nodes that return both value and CCR. The patterns also cover legalization tricks for narrow div/mul, immediate casting, and `sext_inreg`/`mulhs`/`mulhu`.
- Risks: status comments show partial backend maturity; several places use `Pattern = [(null_frag)]`, indicating encode-only instructions or manual selection paths. There are FIXME notes around memory forms consuming CCR, and many narrow-width ops are synthesized through wider-register sequences, which makes correctness dependent on subregister handling.
- Study notes: focus first on the `ADD`/`SUB`/`ADDX`/`SUBX` families and `CMP`, since those line up directly with the lowering file’s CCR logic. Then read the div/mul patterns to understand why the lowering legalizes some widths but punts others to libcalls.
