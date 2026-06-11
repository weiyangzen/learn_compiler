# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ13.td

Source group: `group-006595-0a904b268f08`
Grouped report: `Docs/researches/groups/group-006595-0a904b268f08_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZScheduleZ13.td`

- Purpose: defines the Z13 machine scheduling model and a large regex-driven mapping from instruction names to decode grouping, latency, and functional-unit usage.
- Important symbols/configuration: `Z13Model` sets `UnsupportedFeatures`, `IssueWidth = 6`, `MicroOpBufferSize = 60`, `LoadLatency = 1`, `PostRAScheduler = 1`, `MispredictPenalty = 20`; local `WriteRes` bindings instantiate grouping rules, `LSULatency = 4`, per-latency writes, processor resources (`Z13_FXaUnit`, `Z13_LSUnit`, `Z13_VecUnit`, `Z13_VecFPdUnit`, `Z13_VBUnit`, `Z13_MCD`), and numerous `InstRW` regex assignments spanning scalar, FP, vector, transactional, system, and millicode-heavy instructions.
- Dependencies: uses abstract resources from `SystemZSchedule.td`, feature list `Arch11UnsupportedFeatures.List`, and instruction naming conventions from the generated/defined SystemZ instruction set.
- Integration role: supplies the concrete scheduler/cost model selected by `SystemZProcessors.td` for `arch11`/`z13`, affecting machine scheduling, throughput/latency heuristics, and grouping legality after RA.
- Risks: regex-based classification is powerful but fragile. Renaming instructions or adding variants without updating regexes can leave ops with default or wrong scheduling. Comments explicitly note pseudos expanded right after isel do not need modeling; if that expansion timing changes, the model may miss active instructions.
- Study notes: the file is easier to navigate by category than linearly. The first block establishes the machine model and resources; everything after is essentially an instruction-class database keyed by regex. The `InstRW` assignments also reveal backend naming conventions for many SystemZ instructions and pseudos.
