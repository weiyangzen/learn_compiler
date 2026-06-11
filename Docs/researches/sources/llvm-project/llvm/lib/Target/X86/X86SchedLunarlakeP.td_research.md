# Research: sources/llvm-project/llvm/lib/Target/X86/X86SchedLunarlakeP.td

Source group: `group-006630-8219e914b187`
Grouped report: `Docs/researches/groups/group-006630-8219e914b187_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedLunarlakeP.td`
Defines the Lunarlake P-core scheduling model for LLVM’s X86 backend. It supplies machine-wide limits plus per-instruction port, latency, and micro-op data used by the scheduler and instruction cost heuristics.

Important symbols/configuration:
- `LunarlakePModel`: `IssueWidth = 8`, `MicroOpBufferSize = 792`, `LoadLatency = 4`, `MispredictPenalty = 14`, `LoopMicroOpBufferSize = 200`, `MaxLatency = 100`, `CompleteModel = 0`.
- Port topology is modeled explicitly with 18 logical resources: six integer ALU ports (`LNLPPort00`..`05`), four vector ports (`LNLPVPort00`..`03`), two store-data ports (`10`/`11`), three load AGUs (`20`..`22`), and three store AGUs (`25`..`27`).
- Resource groups such as `LNLPPort00_01_02_03_04_05`, `LNLPVPort00_01_02_03`, `LNLPPort20_21_22`, and `LNLPPortAny` encode shared execution queues and reservation-station capacities.
- `ReadAdvance` definitions capture load-to-use timing (`ReadAfterLd = 4`, vector loads mostly `6`).
- `LNLPWriteResPair` is the core helper for folded-load vs register forms; it appends load-port usage, increases latency, and adjusts uop counts.
- The file mixes broad `WriteRes`/`X86WriteRes` definitions for scheduling classes with many `InstRW` overrides for concrete opcodes and regex-selected instruction families.

Dependencies:
- Relies on LLVM TableGen scheduling infrastructure: `SchedMachineModel`, `ProcResource`, `ProcResGroup`, `WriteRes`, `SchedWriteRes`, `InstRW`, `ReadAdvance`, `SchedWriteVariant`.
- Depends on X86-wide scheduling abstractions and opcode/write-class names defined elsewhere, including `X86FoldableSchedWrite`, `X86WriteRes`, `X86WriteResUnsupported`, `ReadAfter*`, and numerous `Write*` classes/opcodes.

Integration role:
- This is the Lunarlake-specific backend data source that turns generic X86 instruction classes into Lunarlake port pressure, latency, and throughput behavior.
- The bottom half contains many manual overrides (`LNLPWriteResGroupX*`, then `LNLPWriteResGroup*`) that patch gaps where generic class-based scheduling is insufficient or incomplete.

Risks:
- The file explicitly admits incompleteness: comments include `TODO`, `FIXME`, “inferred by smg,” “manual regressive,” “historic value,” and “unsupported.”
- `LNLPPortInvalid` is a workaround resource; any accidental real use would distort scheduling.
- Several operations use `MaxLatency` as a placeholder for microcoded/system/unknown behavior, which is safe for pessimism but weak for fidelity.
- `CompleteModel = 0` means unknown opcodes can still fall back to defaults, so coverage gaps may silently degrade model quality.
- Some vector/AVX-512-era writes are marked unsupported rather than modeled.

Study notes:
- Read this file in layers: machine model -> port/resources -> `ReadAdvance` -> `LNLPWriteResPair` -> generic `WriteRes` classes -> `InstRW` opcode overrides.
- The sequential port naming is intentionally abstracted from Intel’s architectural naming; use the comments rather than assuming external port-number equivalence.
- The `InstRW` regex blocks are the highest-value places to inspect when one concrete opcode behaves differently from its generic write class.
