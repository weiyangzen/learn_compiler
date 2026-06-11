# Research: sources/llvm-project/llvm/lib/Target/X86/X86SchedSkylakeClient.td

Source group: `group-006632-a467f4c809e7`
Grouped report: `Docs/researches/groups/group-006632-a467f4c809e7_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedSkylakeClient.td`
Purpose: concrete TableGen machine model for Skylake client cores. It turns the abstract `Write*`/`Read*` scheduling vocabulary into port usage, latency, uop counts, and special-case instruction mappings used by LLVM’s X86 scheduler and cost heuristics.

Important symbols/configuration:
- `SkylakeClientModel : SchedMachineModel` sets top-level machine facts: `IssueWidth = 6`, `MicroOpBufferSize = 224`, `LoadLatency = 5`, `MispredictPenalty = 14`, `LoopMicroOpBufferSize = 50`, `CompleteModel = 0`.
- Port topology is explicit: `SKLPort0`..`SKLPort7`, grouped into reusable port sets such as `SKLPort23`, `SKLPort0156`, `SKLPort237`.
- `SKLPortAny` models the 60-entry unified scheduler; `SKRCU` models retire bandwidth.
- `ReadAdvance` entries tie the generic reads from `X86Schedule.td` to concrete load-use timing.
- `multiclass SKLWriteResPair` is the core helper: it emits register and folded-load variants, automatically adding `SKLPort23`, extra latency, and extra uops for memory forms.
- Large `defm : ...` blocks bind abstract writes like `WriteALU`, `WriteFAdd`, `WriteVecALU`, `WriteCvt*`, `WriteDiv*`, `WriteJump`, `WriteStore`, etc. to Skylake-client resources.
- `InstRW`/`SchedAlias` groups cover residual opcodes and regex families not handled cleanly by the generic `Write*` families.
- Zero-idiom handling is explicit via `SKLWriteZeroLatency`, `SKLWriteZeroIdiom`, `SKLWriteFZeroIdiom`, `SKLWriteVZeroIdiom*`, plus `IsZeroIdiomFunction`.
- Predicate-based variants refine special cases: `SKLCMOVA_CMOVBErr`, `SKLSETA_SETBErr`.

Dependencies:
- Relies heavily on the generic schedule symbols from `X86Schedule.td`: `WriteALU`, `WriteFAdd*`, `WriteVec*`, `ReadAfterLd`, `ReadAfterVec*Ld`, `WriteRMW`, etc.
- Uses LLVM TableGen scheduling constructs: `SchedMachineModel`, `ProcResource`, `ProcResGroup`, `RetireControlUnit`, `WriteRes`, `ReadAdvance`, `SchedWriteVariant`, `MCSchedPredicate`, `InstRW`, `SchedAlias`.
- References many X86 opcode names and regex families directly; those bindings are part of the backend’s instruction descriptions.

Integration role:
- This is the client-Skylake specialization plugged in by `let SchedModel = SkylakeClientModel in { ... }`.
- It is the implementation layer between generic X86 scheduling abstractions and instruction selection/post-RA scheduling behavior for SKL client targets.
- It also documents which features are intentionally not modeled: many `*Z` forms are marked unsupported, matching the client focus.

Risks:
- `CompleteModel = 0` means unrecognized opcodes fall back to defaults, so coverage gaps silently degrade precision rather than fail.
- There is an explicit `TODO` questioning divider modeling (`SKLDivider` usage), so some divide scheduling may be approximate/inconsistent.
- Many comments admit simplifications: all x86 instructions start from a one-uop model, fused uops are not retired exactly, and store latency is ignored.
- Client-only coverage is visible in the many `X86WriteResPairUnsupported<...Z>` entries; reusing this file for AVX-512-capable parts would be wrong.

Study notes:
- The file is easiest to read in layers: machine constants, port definitions, helper multiclass, major op families, then `InstRW` cleanup groups.
- Compare `SKLWriteResPair` with the generic `X86SchedWritePair` in `X86Schedule.td`; the former is where folded-load policy becomes concrete.
- The zero-idiom section is important because it models dependency breaking, not just latency.
- The dense `SKLWriteResGroup*` section is effectively the exception table for instructions that do not fit the broad write families.
