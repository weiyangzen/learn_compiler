# Research: sources/llvm-project/llvm/test/MC/Xtensa/clamps.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/clamps.s`
This positive `+clamps` test checks a single valid `clamps a3, a4, 7` encoding. It is feature-smoke coverage: enable the extension, parse the mnemonic, encode the immediate. Study note: together with the invalid file, it documents the entire visible operand rule for this extension in a very compact form.
