# Research: sources/llvm-project/llvm/lib/Target/X86/X86SchedSandyBridge.td

Source group: `group-006630-8219e914b187`
Grouped report: `Docs/researches/groups/group-006630-8219e914b187_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedSandyBridge.td`
Defines the Sandy Bridge scheduling model, which also serves as the default X86 subtarget model in LLVM, so it includes entries for some instructions Sandy Bridge itself does not support.

Important symbols/configuration:
- `SandyBridgeModel`: `IssueWidth = 4`, `MicroOpBufferSize = 168`, `LoadLatency = 5`, `MispredictPenalty = 16`, `LoopMicroOpBufferSize = 28`, `CompleteModel = 0`.
- Port model: compute on `SBPort0`, `SBPort1`, `SBPort5`; load/store-address on `SBPort23`; store data on `SBPort4`; special divider resources `SBDivider` and `SBFPDivider`.
- `SBPortAny` models the unified scheduler with `BufferSize = 54`.
- `ReadAdvance` values distinguish scalar/vector load-to-use timings and integer-to-FP forwarding.
- `SBWriteResPair` is the main helper for modeling register vs folded-load forms using `SBPort23`.
- The file assigns generic `WriteRes` classes for most X86 scheduling writes, then layers many `InstRW` groups for instruction-specific behavior.
- Later sections use `SchedWriteVariant` with predicates from `X86SchedPredicates.td` for zero idioms, special `CMOV`, and special `SETCC` forms.

Dependencies:
- Same TableGen scheduling framework as other X86 models.
- Explicitly depends on shared predicate definitions like `ZeroIdiomPredicate`, `IsCMOVArr_Or_CMOVBErr`, and `IsSETAr_Or_SETBEr`.
- Relies on X86-wide `Write*`, `ReadAfter*`, opcode, and scheduling helper definitions.

Integration role:
- Provides the Sandy Bridge-specific scheduler/resource model for instruction selection, machine scheduling, and heuristic cost modeling.
- Because SNB is the default X86 model, it also includes placeholder or guessed scheduling entries for unsupported newer instructions to ensure broad backend coverage.

Risks:
- Multiple comments flag guessed or intentionally approximate data for unsupported instructions.
- `CompleteModel = 0` again allows fallback behavior for uncovered opcodes.
- Several store/load MXCSR and specialized instructions are marked with FIXME-style uncertainty.
- Mixed generic class modeling plus many bespoke `InstRW` exceptions means maintenance risk is concentrated in keeping overrides aligned with opcode evolution.

Study notes:
- The file is a good reference for LLVM’s older-style X86 schedule modeling: compact resource topology, reusable pair macro, then selective opcode overrides.
- The zero-idiom section is especially important: it shows how scheduling predicates feed directly into dependency-breaking and zero-latency modeling.
- Compare this file with Lunarlake to see the evolution from a small 6-port model to a much more granular port and queue model.
