# Research: sources/llvm-project/llvm/lib/Target/X86/X86FixupLEAs.cpp

Source group: `group-006616-897a2145dc10`
Grouped report: `Docs/researches/groups/group-006616-897a2145dc10_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86FixupLEAs.cpp`
Purpose: post-RA X86 machine pass that rewrites address computations around `LEA`. It both creates LEAs from nearby reg-producing instructions when `leaUsesAG()` favors AGU usage, and removes/splits LEAs into `ADD`/`INC`/`DEC`/`SUB` forms when microarchitecture or code size makes LEA undesirable.

Important symbols/configuration:
- `FixupLEAsImpl` holds the actual logic; `FixupLEAsLegacy` and `X86FixupLEAsPass::run` are legacy/new-PM wrappers.
- Subtarget knobs drive behavior: `slowLEA()`, `slow3OpsLEA()`, `leaUsesAG()`, `slowIncDec()`, `useLeaForSP()`.
- `postRAConvertToLEA` only converts a small safe opcode set after register allocation, relying on `convertToThreeAddress`.
- `optTwoAddrLEA`, `optLEAALU`, `processInstructionForSlowLEA`, and `processInstrForSlow3OpLEA` are the main transforms.
- Size bias is block-sensitive via `shouldOptimizeForSize(&MBB, PSI, MBFI)`.

Dependencies/integration:
- Uses `X86InstrInfo`, `X86RegisterInfo`, `TargetSchedModel`, profile summary, and machine block frequency info.
- Operates on physical registers only (`setNoVRegs()` required).
- Preserves CFG analyses but mutates machine instructions and debug substitutions.

Risks:
- Heuristics are latency-distance based (`INSTR_DISTANCE_THRESHOLD = 5`) and depend on schedule model accuracy.
- Several transforms require dead `EFLAGS`; mis-modeling liveness would change flags semantics.
- `runOnMachineFunction` unconditionally returns `true`, so the pass reports changes even if no instruction changed.
- `LEA64_32r` handling carries special implicit uses and has explicit TODO/FIXME notes.

Study notes:
- Read in two passes per block: first removes/rewrites existing LEAs, second opportunistically creates LEAs for base/index producers.
- The `optLEAALU` pattern is notable: it replaces `lea` feeding `add/sub` with two ALU ops if register interference and flag constraints permit.
- Debug info is actively maintained with `substituteDebugValuesForInst`.
