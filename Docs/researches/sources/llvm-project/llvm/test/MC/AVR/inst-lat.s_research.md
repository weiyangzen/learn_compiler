# Research: sources/llvm-project/llvm/test/MC/AVR/inst-lat.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-lat.s`
Same structure as `lac/las`, validating `lat Z, rN` under `-mattr=rmw`. Risk is shared decoder-table confusion among the three RMW mnemonics.
