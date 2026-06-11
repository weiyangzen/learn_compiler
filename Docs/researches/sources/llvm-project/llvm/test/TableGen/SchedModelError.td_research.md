# Research: sources/llvm-project/llvm/test/TableGen/SchedModelError.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/SchedModelError.td`
Negative `-gen-subtarget` test for schedule completeness. `TestInst`, `TestSchedModel` with `CompleteModel = 1`, and `TestProcessor` ensure tblgen diagnoses missing scheduling data for an instruction when a machine model claims completeness; dependency is `llvm/Target/Target.td`. Risk covered is silent acceptance of incomplete scheduling models.
