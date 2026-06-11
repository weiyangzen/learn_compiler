# Research: sources/llvm-project/llvm/test/MC/MachO/undefined-directional.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/undefined-directional.s`
Purpose: negative test for undefined directional labels like `1b`, `1f`, and `2f`. Important symbols/configuration: `not llvm-mc`, `#line` remapping to `wibble.s` and `invalid.s`, and exact diagnostic text `directional label undefined`. Integration role: guards source-location handling in diagnostics; risk is losing file/line fidelity or changing the error kind.
