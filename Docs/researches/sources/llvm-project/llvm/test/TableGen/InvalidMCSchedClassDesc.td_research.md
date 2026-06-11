# Research: sources/llvm-project/llvm/test/TableGen/InvalidMCSchedClassDesc.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/InvalidMCSchedClassDesc.td`
Purpose: tests generated `MCSchedClassDesc` validity markers when instructions lack resource assignments in incomplete scheduling models. Important symbols are `Inst_A/B`, `SchedModel_A/B/C`, `Write_*`, and `InstRW`; dependency is subtarget generation. Integration role: verifies unassigned instructions get sched-class ID `8191` in the relevant model, while fully-covered models produce valid class IDs. Risk/study note: good reference for how “invalid” scheduling classes are represented, including typo-preserving comments like “resoures.”
