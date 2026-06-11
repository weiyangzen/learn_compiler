# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedRocket.td

Source group: `group-006574-553f6b7ee259`
Grouped report: `Docs/researches/groups/group-006574-553f6b7ee259_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedRocket.td`
- Purpose: compact schedule model for the in-order Rocket core family, meant for MachineScheduler heuristics and general instruction costing.
- Important symbols/configuration: `RocketModel` is single-issue, in-order (`MicroOpBufferSize = 0`, `IssueWidth = 1`) with `LoadLatency = 3`, `MispredictPenalty = 3`, `CompleteModel = false`. `UnsupportedFeatures` directly disables several feature predicates at the model level, including vector support.
- Resource design is minimal: separate one-wide resources for integer ALU, integer mul, memory, branch, FP ALU, plus buffered div/sqrt units (`RocketUnitIDiv`, `RocketUnitFPDivSqrt` with `BufferSize = 1`) to represent long-latency serialized execution.
- Scalar coverage includes integer ALU/mul/div/rem, loads/stores/atomics, scalar FP arithmetic/conversions/div/sqrt, CSR/nop, and a special `InstRW<[WriteIALU], (instrs COPY)>` to pin `COPY` scheduling.
- Dependencies: common RISCV schedule IDs and unsupported-extension multiclasses. This file does not use the shared RVV LMUL/SEW scheduling metaprogramming at all.
- Integration role: provides a classic in-order baseline with explicit worst-case div/rem timings and a small set of pipeline resources; useful for Rocket-derived cores and for comparing against later SiFive designs that are also in-order but vector-capable.
- Risks: many extensions are unsupported (`Zba/Zbb/Zbc/Zbs/Zbkb/Zbkx/Zfa/Zfhmin/V/...`), so schedule quality outside the base scalar ISA is intentionally limited. `CompleteModel = false` and worst-case latency comments imply conservative rather than cycle-accurate behavior.
- Study notes: this is the cleanest example of a scalar-only in-order TableGen schedule. The direct `UnsupportedFeatures` list is notable because most other files rely mainly on `UnsupportedSched*` records instead.
