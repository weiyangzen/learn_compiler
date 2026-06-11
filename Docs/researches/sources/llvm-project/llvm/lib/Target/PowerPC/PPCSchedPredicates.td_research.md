# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCSchedPredicates.td

Source group: `group-006556-5dffd3584fa3`
Grouped report: `Docs/researches/groups/group-006556-5dffd3584fa3_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCSchedPredicates.td`
- Purpose: Auto-generated scheduling predicate definitions used by PPC scheduler models.
- Key symbols: `P10W_BF_7C_Pred`, `P10W_CY_7C_Pred`, `P10W_MM_10C_Pred`, each a `MCSchedPredicate<CheckOpcode<[... ]>>`.
- Content: Large opcode lists classify instructions by pipeline/latency buckets for Power10 write resources: BF 7-cycle, CY 7-cycle, MM 10-cycle.
- Dependencies: Consumed by Power10 schedule descriptions included later via `PPCSchedule.td`; depends on opcode names from `PPCInstrInfo.td`.
- Integration role: Lets schedule models express predicates once and reuse them in itinerary/resource rules.
- Risks/study notes: Because it is generated and list-driven, the main maintenance risk is opcode-list staleness or accidental duplication. There are visible duplicates (`VEXPTEFP`, `XXMFACC`) that are harmless but signal generator output quality more than hand-tuned intent.
