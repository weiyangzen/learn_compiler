# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrVIS.td

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrVIS.td`
Purpose: defines VIS, VIS2, and VIS3 SIMD/media-style SPARC extensions plus a small set of FP-immediate and bitcast/arith lowering patterns.

Important symbols/configuration: `VISInstFormat` and helper classes (`VISInst`, `VISInst0/1/2/D`, `VISInstID`) abstract the common VIS encoding. Predicate blocks group VIS1 (`HasVIS`), VIS2 (`HasVIS2`), and VIS3 (`HasVIS3`) instructions. Pattern leaves `fpimm0`, `fpnegimm0`, `fpimmhalf`, `fpnegimmhalf` enable materialization and half-sum/sub idioms.

Dependencies/integration: integrates into the base SPARC instruction set via inclusion from `SparcInstrInfo.td`. Uses base SPARC integer/FP instructions in composite VIS3 patterns, e.g. `SETHIi`, `SLLXri`, `ADDri`, `UMULXHI`, `SUBrr`, `ANDrr`, `SRAXri`, and V9-only moves for bitcasts.

Risks: many VIS instructions are exposed only as encodings with no generic DAG patterns, so vector codegen coverage is partial. Comments explicitly state LLVM does not yet really use VIS for vector register TTI/costing. Some patterns are ad hoc, e.g. signed high-multiply expansion and FP immediate synthesis, which are sensitive to legalization and type-width assumptions.

Study notes: treat this as an augmentation layer, not a full vector backend. The most useful parts for codegen behavior are the VIS3 patterns for `ctlz`, bitcasts, negated FP ops, and halve-by-0.5 idioms.
