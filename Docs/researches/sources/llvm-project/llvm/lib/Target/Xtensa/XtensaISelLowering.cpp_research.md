# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaISelLowering.cpp

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaISelLowering.cpp`
- Core lowering file: configures legal/expand/custom actions, calling conventions, custom DAG lowering, varargs, select expansion, volatile memory barriers, TLS, jump tables, and atomic pseudo insertion.
- Important symbols/config:
  - Constructor legalizes based on features: floats, boolean regs, `Mul32`, `Div32`, `MINMAX`, `S32C1I`, `THREADPTR`, etc.
  - ABI/calls: `CC_Xtensa_Custom`, `LowerFormalArguments`, `LowerCall`, `LowerReturn`, `toCallerWindow`, long-call path via constant-pool load.
  - Address-like lowering: `LowerImmediate`, `LowerGlobalAddress`, `LowerGlobalTLSAddress`, `LowerBlockAddress`, `LowerJumpTable`, `LowerConstantPool`, `getAddrPCRel`.
  - Control/data ops: `LowerSELECT_CC`, `LowerBR_JT`, `LowerSHIFT*Parts`, `LowerVASTART/VAARG/VACOPY`, `EmitInstrWithCustomInserter`.
- Dependencies: `XtensaConstantPoolValue`, `XtensaMachineFunctionInfo`, `XtensaSelectionDAGInfo`, generated calling-conv tables, and many custom ISD ops from `XtensaOperators.td`.
- Integration role: this is the semantic center of the backend. It connects IR-level operations and ABI requirements to target-specific DAG nodes and pseudos later materialized by instruction selection/custom inserters/asm printer.
- Risks:
  - `isLongCall` always returns true, so all direct calls are forced through literal-pool indirection.
  - `LowerConstantPool` rejects machine CP entries outright, so only generic constants flow through that path.
  - TLS only supports emulated, local-exec, and initial-exec; otherwise emits diagnostics/poison.
  - `LowerVAARG` logic is subtle and ABI-specific; off-by-one/alignment bugs here would be hard to notice.
  - Volatile load/store handling inserts `MEMW` broadly, including empty memoperand cases.
- Study notes: follow one end-to-end flow such as external call or TLS global: lowering creates `XtensaConstantPoolValue`, asm printer emits literal, and loads use `PCREL_WRAPPER`/`L32R`.
