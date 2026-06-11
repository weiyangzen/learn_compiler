# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVScheduleV.td

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVScheduleV.td`
Purpose: generic vector scheduling framework for RVV and related vector extensions. It defines the combinatorial namespace of LMUL/SEW-sensitive schedule symbols and provides default “unsupported V” expansion.

Important symbols/configuration: `SchedMxList` and its filtered variants (`SchedMxListW`, `SchedMxListF`, `SchedMxListEEW*`, etc.) encode legal LMUL sets for different instruction classes. `SchedSEWSet` computes legal SEWs per LMUL, with assertions forbidding invalid FP/LMUL combinations. The `LMUL*`/`LMULSEW*` multiclasses auto-generate `SchedWrite`, `SchedRead`, `WriteRes`, `ReadAdvance`, and variant aliases for `(name, LMUL)` or `(name, LMUL, SEW)` families. Large blocks then declare schedule names for nearly all RVV instruction groups.

Dependencies: depends on TableGen metaprogramming primitives and is included from `RISCVSchedule.td`. CPU models either provide concrete `WriteRes`/`ReadAdvance` overrides for these generated symbols or instantiate `UnsupportedSchedV`.

Integration role: this file is the scalable scheduling substrate for vector instructions. It lets a CPU model describe vector timing compactly without hand-writing every LMUL/SEW combination, and it standardizes naming for later instruction definitions.

Risks: the meta layer is dense. Bugs in legal LMUL/SEW set construction or in variant aliasing would replicate broadly across many generated records. Several helpers depend on preconditions like sorted LMUL lists and existing symbol names; violations would fail in TableGen or create subtle mismatches.

Study notes: the most important concepts are `*_WorstCase` synthetic records, filtered LMUL lists for widening/floating-point cases, and the separation between symbol generation and actual resource assignment. The bottom `UnsupportedSchedV` block is also a template for how unsupported-extension handling scales to vectors.
