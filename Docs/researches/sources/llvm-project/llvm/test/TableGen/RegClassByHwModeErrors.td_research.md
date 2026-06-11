# Research: sources/llvm-project/llvm/test/TableGen/RegClassByHwModeErrors.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegClassByHwModeErrors.td`
Purpose: split-file suite of negative tests around `RegClassByHwMode`. Important symbols are shared `PtrRC` plus failing cases for bad alias registers, unsupported static-predicate resolution, invalid `CompressPat`, missing `DefaultMode` VT resolution, and duplicate mode entries; dependencies are split-file execution and `Common/RegClassByHwModeCommon.td`. Integration role: ensures diagnostics are surfaced at use sites rather than crashes, with notes back to the offending definition. Risk/study note: documents unsupported but tempting patterns, especially static predicate narrowing that TableGen does not currently exploit.
