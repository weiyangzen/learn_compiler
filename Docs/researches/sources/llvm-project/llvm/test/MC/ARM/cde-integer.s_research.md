# Research: sources/llvm-project/llvm/test/MC/ARM/cde-integer.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/cde-integer.s`
- Purpose: positive and negative coverage for integer CDE/GCP instructions plus IT-block predication rules.
- Important symbols/config: uses `+cdecp0/+cdecp1`; validates GCP `mrc`/`mcr2`, CDE `cx1/cx2/cx3` and dual-register `d/da` forms, predicated `ae` spellings, APSR operand acceptance, and detailed failures for wrong coprocessor config, immediate range, register class, and consecutive-register constraints.
- Dependencies/integration: directly exercises ARM MC’s custom operand validators for CDE integer instructions and Thumb IT predicability checks.
- Risks/study notes: this is the most complete CDE integer matcher spec in the prompt; dual-register forms require even, consecutive GPR pairs and are easy to break during parser refactors.
