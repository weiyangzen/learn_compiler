# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublt-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ssublt-diagnostics.s`
Purpose: negative diagnostics for `ssublt`. It is focused on rejecting invalid same-width forms and preserving the specific `movprfx` unpredictability message, so changes in operand validation or diagnostic text will surface here.
