# Research: sources/llvm-project/llvm/tools/llvm-mca/llvm-mca.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/llvm-mca.cpp`
- Purpose: main driver for llvm-mca; parses CLI options, builds target/MC context, parses analysis and instrumentation regions, lowers `MCInst` to `mca::Instruction`, constructs simulation or instruction-table pipelines, attaches views, runs them, and prints text or JSON.
- Important symbols/config: many `cl::opt` flags control target (`-march`, `-mtriple`, `-mcpu`, `-mattr`), simulation sizing (`-iterations`, `-dispatch`, queue/register sizes), view selection (`-all-views`, `-all-stats`, `-timeline`, `-resource-pressure`, `-instruction-info`, `-bottleneck-analysis`), and tolerance for unsupported input (`-skip-unsupported-instructions`). `processViewOptions()` applies umbrella toggles with last-occurrence precedence; `PipelineOptions` wires simulation overrides, including `EnableBottleneckAnalysis`.
- Dependencies: broad MC/MCA stack including `CodeRegionGenerator`, `InstrumentManager`, `InstrBuilder`, `Context`, `Pipeline`, `EntryStage`, `InstructionTables`, `PipelinePrinter`, target-specific `CustomBehaviour`, `InstrPostProcess`, and all bundled views.
- Integration role: orchestration layer for the whole tool. It decides between two flows: instruction-table mode (single-iteration entry stage + `InstructionTables`) and backend-simulation mode (default pipeline + selected views).
- Risks: several behaviors depend on runtime target support: no sched model exits hard; custom behaviour/instrument manager/post-process are optional and fall back to defaults; dropped instructions under `-skip-unsupported-instructions` reduce accuracy but analysis continues. JSON/text feature parity varies because some views are non-serializable or serialize only subsets.
- Study notes: `CircularSourceMgr` iteration count is `1` when printing instruction tables, otherwise CLI `Iterations`; bottleneck analysis only runs on out-of-order targets and warns otherwise.
