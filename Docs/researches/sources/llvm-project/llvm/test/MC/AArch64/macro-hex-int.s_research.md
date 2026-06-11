# Research: sources/llvm-project/llvm/test/MC/AArch64/macro-hex-int.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/macro-hex-int.s`
Purpose: checks macro argument tokenization when the argument looks like a hex-like vector width suffix (`8h`). It verifies `.macro do_add sz` preserves the token in `v0.\sz`; integration is macro expansion + NEON parser interaction.
