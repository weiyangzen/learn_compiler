# Research: sources/llvm-project/llvm/test/MC/Xtensa/debug-invalid.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/debug-invalid.s`
This is a focused negative test for the `break` instruction under `+debug,+density`, checking that the first immediate is limited to `[0, 15]`. Integration role: operand validation for the debug extension. Risk is small, but the dedicated file keeps the extension’s error behavior separate from general invalid-core coverage.
