# Research: sources/llvm-project/llvm/lib/Target/X86/X86SchedAlderlakeP.td

Source group: `group-006628-99c95bcb5c0f`
Grouped report: `Docs/researches/groups/group-006628-99c95bcb5c0f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedAlderlakeP.td`
- Purpose: TableGen scheduling model for Alder Lake P-cores, supplying machine-model parameters, execution resources, read advances, and per-instruction/per-schedwrite latency/uop/port usage for scheduling and cost heuristics.
- Important symbols/configuration:
  - Top-level `AlderlakePModel : SchedMachineModel` sets `IssueWidth = 6`, `MicroOpBufferSize = 512`, `LoadLatency = 5`, `MispredictPenalty = 14`, `LoopMicroOpBufferSize = 72`, `CompleteModel = 0`.
  - Port/resource model defines 12 ports plus grouped resources like `ADLPPort00_01_05_06_11`, `ADLPPort04_09`, `ADLPPort02_03_07_08_10`.
  - `ReadAdvance` entries model operand availability after loads.
  - Reusable multiclass `ADLPWriteResPair` encodes reg vs folded-load variants.
  - Large body of `WriteRes`, `X86WriteRes`, `InstRW`, and `instregex` declarations maps instruction families to ports, latency, release cycles, and micro-op counts.
- Dependencies visible here:
  - Consumes generic LLVM scheduling/TableGen constructs and X86 scheduling helper multiclasses/macros such as `X86WriteRes`, `X86WriteResPairUnsupported`, `X86FoldableSchedWrite`.
  - Depends on X86 opcode names and sched-write names defined elsewhere.
- Integration role:
  - Feeds the X86 scheduler, itinerary-like latency queries, and instruction cost heuristics for this microarchitecture.
  - Encodes both generic resource classes and many instruction-specific overrides, including scalar/vector, legacy/AVX/AVX512, system instructions, memory forms, and unsupported feature markers.
- Risks:
  - This file is performance-critical data; wrong latencies or port sets won’t miscompile immediately but can skew scheduling and benchmarking.
  - `CompleteModel = 0` means some opcodes can still fall back to defaults; coverage gaps matter.
  - The file is generated/inferred in part (“infered by smg” comment), so manual edits should respect the generator’s conventions and naming patterns.
- Study notes:
  - Read the top resource/group definitions first; the thousands of later `InstRW` entries are much easier once the port-group vocabulary is familiar.
  - Useful landmarks are the explicit groups for returns/calls/jumps, vector loads/stores, and unsupported AVX512 schedwrites.
