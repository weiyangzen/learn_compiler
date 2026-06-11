# Research: sources/llvm-project/llvm/test/MC/Hexagon/nowarn.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/nowarn.s`
Tests warning handling modes with Hexagon HVX assembly: normal warnings, `--no-warn`, and `--fatal-warnings`. Important configuration is the `.warning` directive plus packeted vector ops expected to warn; it integrates as frontend diagnostics policy coverage. Risk is non-obvious source of the second warning, so study both directive-driven and instruction-driven warnings.
