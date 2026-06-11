# Research: sources/llvm-project/llvm/test/TableGen/RegisterByHwModeErrors.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegisterByHwModeErrors.td`
Purpose: split-file negative suite for `RegisterByHwMode`. Important symbols are failing `BadReg` definitions for wrong regclass membership, fake register-class-like bases, duplicate mode entries, and unsupported SelectionDAG patterns; dependency is `Common/RegisterByHwModeCommon.td`. Integration role: ensures use-site diagnostics explain membership violations and explicitly reject SDAG support rather than crashing. Risk/study note: this file defines the current feature boundary for `RegisterByHwMode`.
