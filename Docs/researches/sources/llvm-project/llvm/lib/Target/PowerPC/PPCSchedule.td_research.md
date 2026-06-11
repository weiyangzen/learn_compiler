# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCSchedule.td

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSchedule.td`
- Purpose: Central schedule/include hub for PPC itinerary classes and per-processor schedule files.
- Key symbols: many `InstrItinClass` defs (`IIC_IntSimple`, `IIC_LdStLoad`, `IIC_FPDivD`, etc.), then includes for `PPCInstrInfo.td`, predicates, and all processor schedule fragments.
- Dependencies: Every processor-specific schedule file relies on the shared itinerary class names declared here.
- Integration role: Normalizes scheduling vocabulary across G3/G4/G5/P7/P8/P9/P10/A2/E500/etc. and wires in generated predicate support.
- Risks/study notes: Adding new opclasses requires coordination across all schedule fragments or they will fall back to incomplete/default modeling.
