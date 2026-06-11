# Research: sources/llvm-project/llvm/lib/Target/X86/GISel/X86InstructionSelector.cpp

Source group: `group-006610-055497c4d081`
Grouped report: `Docs/researches/groups/group-006610-055497c4d081_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86InstructionSelector.cpp`
Purpose: x86 GlobalISel instruction selector. It combines a generated matcher with substantial handwritten fallback selection for generic MIR that TableGen does not cover.

Important symbols and behavior:
- `X86InstructionSelector` owns the selection entry point plus many custom helpers.
- `selectImpl` is generated from `X86GenGlobalISel.inc`; `select` falls back to handwritten cases when needed.
- `getRegClass` maps `(LLT, RegisterBank)` to concrete x86 register classes.
- Custom selectors cover load/store, frame index / GEP, globals, constants, trunc/ext, integer and FP compares, add/sub with carry, vector extract/insert/merge/unmerge, conditional branch, FP constants, mul/div/rem, and `G_SELECT`.
- `X86SelectAddress` folds simple pointer-producing ops into `X86AddressMode`.

Dependencies:
- Generated GlobalISel predicates/matcher from `X86GenGlobalISel.inc`.
- x86 target helpers: `X86InstrBuilder`, `X86InstrInfo`, `X86RegisterBankInfo`, `X86RegisterInfo`, `X86Subtarget`.
- Generic MIR utilities and register-bank infrastructure.

Integration role:
- Converts legalized generic MIR into concrete x86 machine instructions before later machine passes.

Risks and limitations:
- Many `TODO`/`FIXME` comments indicate partial coverage and reliance on handwritten special cases.
- Address selection rejects TLS, PIC-base-relative cases, and some non-small/large code model paths.
- The handwritten `selectLoadStoreOp` path only rewrites pointer-typed load/store opcodes; other memory forms appear to rely on generated selection.
- Several paths assume virtual regs, matching register banks, or specific vector sizes.

Study notes:
- Separate the generated path from the C++ fallback path when reading.
- The most informative custom code paths are `selectCopy`, `X86SelectAddress`, `materializeFP`, and `selectMulDivRem`; they encode many x86-specific constraints that TableGen alone does not express.
