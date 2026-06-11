# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedule.td

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedule.td`
Purpose: master registry of scalar RISC-V scheduler symbols. It defines the shared `SchedWrite`/`SchedRead` names that CPU models bind to hardware resources and it provides “unsupported” multiclasses that zero out schedule entries for missing extensions.

Important symbols/configuration: the file declares most scalar write/read IDs (`WriteIALU`, `WriteAtomic*`, FP arithmetic/conversion/move/load/store, `Read*` peers). `PredicateProlog` injects a typed `RISCVInstrInfo *TII` into schedule predicates. Unsupported multiclasses such as `UnsupportedSchedF`, `UnsupportedSchedD`, `UnsupportedSchedQ`, `UnsupportedSchedZfhmin`, `UnsupportedSchedA`, `UnsupportedSchedZfa`, `UnsupportedSchedSFB`, and `UnsupportedSchedZabha` emit empty `WriteRes` plus neutral `ReadAdvance`.

Dependencies: includes extension schedule files `RISCVScheduleZb.td`, `RISCVScheduleV.td`, `RISCVScheduleXSf.td`, and `RISCVScheduleZvk.td`. CPU-specific schedule files like NanHu consume these symbols.

Integration role: this is the ABI-like schedule vocabulary for the RISC-V backend. TableGen-generated instruction itineraries and CPU models depend on these stable symbolic names; unsupported multiclasses give each CPU model a concise way to disable entire extension families without duplicating entries.

Risks: the file is mostly declarative but high fan-out means renaming or omission breaks many CPU models. The unsupported multiclasses only model absence, not legality; backend correctness still depends on feature checks elsewhere. Comments occasionally distinguish architectural scope (`RV64I only`) that CPU models must respect when binding resources.

Study notes: treat this as the central schedule namespace. Understanding downstream CPU files is much easier once the scalar read/write taxonomy and unsupported-extension pattern here are clear.
