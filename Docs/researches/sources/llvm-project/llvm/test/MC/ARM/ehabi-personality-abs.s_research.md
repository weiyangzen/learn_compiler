# Research: sources/llvm-project/llvm/test/MC/ARM/ehabi-personality-abs.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ehabi-personality-abs.s`
Purpose: regression test that an absolute definition of `__aeabi_unwind_cpp_pr0` does not crash MC and still yields a `R_ARM_NONE` relocation. Important symbol is `__aeabi_unwind_cpp_pr0 = 0xdeadbeef`; integration is malformed-yet-tolerated EH personality reference handling; risk is intentionally encoding invalid usage.
