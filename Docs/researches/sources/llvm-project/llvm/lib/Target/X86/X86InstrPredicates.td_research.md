# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrPredicates.td

Source group: `group-006624-aad0781c88fd`
Grouped report: `Docs/researches/groups/group-006624-aad0781c88fd_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrPredicates.td`
- Purpose: central predicate catalog for feature gating, mode gating, code-model decisions, and per-function selection heuristics in X86 TableGen.
- Important symbols/configuration:
  - The opening comment is key: it explains the backend’s model for EGPR/APX promotion across legacy, VEX, and EVEX encoding spaces.
  - Feature predicates map almost 1:1 to `X86Subtarget` queries: `HasEGPR`, `HasNDD`, `HasKL`, `HasWIDEKL`, `HasRAOINT`, `HasSGX`, `HasMOVRS`, `HasCMPCCXADD`, and many more.
  - Mode/ABI predicates: `In64BitMode`, `Not64BitMode`, `IsX32Mode`, `IsLP64`, `In16BitMode`, `In32BitMode`, `IsWin64`, `NotWin64`.
  - Per-function recomputed predicates: `OptForSize`, `OptForMinSize`, `UseIncDec`, calling-convention checks, import-call optimization flags.
  - Hardware modes at the end (`X86_32`, `X86_64`, `X86_64_X32`) feed register/operand definitions.
- Dependencies: `X86Subtarget`, `MachineFunction`, `TargetMachine`, assembler predicate support, and frame-lowering/calling-convention helpers.
- Integration role: every feature-duplicated instruction family in this subset depends on these predicates for legal selection and for assembler acceptance.
- Risks:
  - Some predicates encode policy preference, not mere availability (`HasEGPR` vs promoted legacy forms, `PreferLegacySetCC`, `UseIncDec`), so misuse can change code quality or legality.
  - `RecomputePerFunction = 1` predicates depend on `MF`; using them where only subtarget-global behavior is intended would be incorrect.
- Study notes: when reading duplicate instruction defs in other files, check here first to understand why both forms exist and which one should win.
