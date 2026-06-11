# Research: sources/llvm-project/llvm/test/MC/AVR/inst-st.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-st.s`
Store-addressing mirror of `inst-ld.s` for `st` with `X/Y/Z`, postincrement, and predecrement under `-mattr=sram`. Important behavior: `Y`/`Z` base-only forms disassemble canonically as `std +0`.
