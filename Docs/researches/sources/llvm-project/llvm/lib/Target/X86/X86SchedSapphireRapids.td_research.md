# Research: sources/llvm-project/llvm/lib/Target/X86/X86SchedSapphireRapids.td

Source group: `group-006631-c53977e282e0`
Grouped report: `Docs/researches/groups/group-006631-c53977e282e0_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedSapphireRapids.td`
Defines the LLVM X86 scheduling model for Intel Sapphire Rapids in TableGen form. It sets top-level machine characteristics in `SapphireRapidsModel` (`IssueWidth = 6`, `MicroOpBufferSize = 512`, `LoadLatency = 5`, `MispredictPenalty = 14`, `LoopMicroOpBufferSize = 72`, `CompleteModel = 0`) and then describes execution resources, operand read timing, per-`SchedWrite` resource usage, and large `InstRW` mappings from concrete opcodes to those scheduling descriptions.

Important symbols/configuration:
- `ProcResource` ports `SPRPort00`..`SPRPort11` model 12 issue ports; `SPRPortInvalid` is an explicit workaround resource for cases that should not schedule normally.
- `ProcResGroup` aggregates ports into execution domains such as `SPRPort00_01_05_06_11`, `SPRPort04_09`, `SPRPort02_03_07_08_10`, plus `SPRPortAny`. Some groups set `BufferSize`, encoding reservation-station capacity.
- `ReadAdvance` entries (`ReadAfterLd`, `ReadAfterVec*Ld`, `ReadInt2Fpu`) adjust when dependent operands become available relative to default load timing.
- `multiclass SPRWriteResPair` is the main helper for foldable instructions: it emits a register form and a folded-load form, adding load ports, load latency, and extra uops for the folded variant.
- The bulk of the file is `WriteRes`/`X86WriteRes`/`X86WriteResUnsupported` definitions for abstract scheduler writes, followed by hundreds of `SchedWriteRes` groups and `InstRW` bindings using `instregex` or explicit `instrs`.

Dependencies and integration role:
- Depends on LLVM TableGen scheduling primitives visible here: `SchedMachineModel`, `ProcResource`, `ProcResGroup`, `ReadAdvance`, `WriteRes`, `SchedWriteRes`, `InstRW`, `instregex`.
- Also depends on X86-specific scheduler abstractions declared elsewhere, especially `X86FoldableSchedWrite`, `X86WriteRes`, `X86WriteResUnsupported`, and the many `Write*`/instruction IDs referenced by name.
- Integrated into LLVM’s X86 backend as one CPU-specific machine model used by instruction scheduling and instruction cost heuristics; opcode names and regex mappings tie this file directly to generated X86 instruction definitions.

Risks and notable quirks:
- The file is largely data-heavy and apparently partially generated (“infered by smg”), so correctness risk is mostly in stale or misgenerated latency/port data rather than control flow bugs.
- `CompleteModel = 0` means unknown opcodes may fall back to defaults; coverage gaps can silently degrade scheduling quality instead of failing hard.
- There is an explicit warning comment for `WriteFSqrt64Z`: “negative load latency,” which suggests at least one modeled folded-load case is compensating for imperfect source data or generator behavior.
- Some operations use `SapphireRapidsModel.MaxLatency` or very large latencies for microcoded/system/non-temporal cases; these are heuristic placeholders and can strongly affect scheduler behavior.
- Regex-based `InstRW` coverage is dense and order-sensitive in practice; maintenance errors can misclassify instructions or leave new opcode forms unmatched.

Study notes:
- Read it in layers: machine model constants, port/resource topology, operand read timing, reusable write helpers, base `WriteRes` definitions, then `InstRW` bindings.
- The `SPRWriteResPair` helper explains most register-vs-memory duplication in the file and is the key pattern to understand first.
- The many `SPRWriteResGroupN` entries are effectively normalized resource bundles reused across opcode families; they are worth sampling by instruction class rather than reading sequentially.
- For backend research, compare this structure with other `X86Sched*.td` models to see what is architectural policy versus Sapphire Rapids-specific tuning.
