# Research: sources/llvm-project/llvm/lib/Target/X86/X86SchedBroadwell.td

Source group: `group-006629-29def5a5d945`
Grouped report: `Docs/researches/groups/group-006629-29def5a5d945_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedBroadwell.td`
Purpose: Broadwell-specific LLVM TableGen scheduling model for X86. It defines issue width, ROB-like buffer sizes, load/mispredict costs, port topology, per-instruction `WriteRes` mappings, and special-case scheduling predicates used by the machine scheduler and cost heuristics.

- Key model config is `BroadwellModel`: `IssueWidth = 4`, `MicroOpBufferSize = 192`, `LoadLatency = 5`, `MispredictPenalty = 16`, `LoopMicroOpBufferSize = 50`, `CompleteModel = 0`.
- Core resources are ports `BWPort0`..`BWPort7`, grouped into mixed execution/address/store sets such as `BWPort23`, `BWPort237`, `BWPort0156`; `BWPortAny` models the 60-entry unified scheduler.
- `BWDivider` and `BWFPDivider` model serialized divide/sqrt resources; comments admit inconsistent usage for integer divide.
- `ReadAdvance` rules define operand readiness after loads and int-to-fp transfers; Broadwell tunes vector-load readiness to `5/5/6` cycles for scalar/XMM/YMM-like categories.
- `BWWriteResPair` is the main abstraction: it emits register and folded-load variants for a `SchedWrite`, automatically adding load port pressure, latency, and micro-ops to the folded form.
- The file maps a very large set of generic X86 scheduling classes (`WriteALU`, `WriteFAdd`, `WriteVecLogic`, `WriteCvt*`, gathers, AES, fences, system ops, etc.) onto Broadwell resources via `WriteRes`, `X86WriteRes`, `InstRW`, and `SchedAlias`.
- Late-file `BWWriteResGroup*` definitions handle instruction-pattern exceptions not covered cleanly by generic write classes, often via `instregex`; these are effectively hand-authored overrides for ABI-relevant opcodes like calls, shifts, gathers, x87 ops, string ops, and system instructions.
- Integration role: this file plugs into LLVM’s X86 backend scheduling tables, sharing generic symbols and predicates defined elsewhere (`X86FoldableSchedWrite`, `ZeroIdiomPredicate`, `IsCMOV...`, `IsSETA...`, `Write*` classes).
- Important behavior tweaks include zero-idiom modeling (`BWWriteZeroLatency`, `BWWrite*ZeroIdiom*` variants), CMOV/SETCC extra-uop handling when both Z and C flags are used, and explicit `IsZeroIdiomFunction` dependency-breaking declarations.
- Risks: the file is long and manually curated, so drift between comments and numbers is easy; exception groups and regex-based mappings are hard to audit; divide/resource comments already show some modeling inconsistency; `CompleteModel = 0` means unknown opcodes fall back to defaults rather than being exhaustively modeled.
- Study notes: read this in layers: machine model and ports first, then `BWWriteResPair`, then broad instruction families, then exception groups, then zero-idiom/predicate variants. Comparing it to Haswell shows Broadwell is mostly a tuned sibling model rather than a totally new structure.
