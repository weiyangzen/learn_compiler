# Research: sources/llvm-project/llvm/test/MC/AVR/inst-movw.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-movw.s`
Tests word moves under `-mattr=movw`, covering several even-register pairs and boundary pairs like `r0`/`r30`. Risk is pair validation and even-register normalization; integration role is feature-gated word-register handling.
