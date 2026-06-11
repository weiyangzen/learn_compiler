# Research: sources/llvm-project/llvm/test/MC/Xtensa/directive-literal.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/directive-literal.s`
This test covers Xtensa literal-pool directives and auto-literal generation. It emits explicit `.literal` entries, uses `.literal_position`, then shows that `movi a4, 30000` is lowered into an auto-generated literal plus `l32r`, while `movi a5, 1000` stays inline. Integration role: assembler directive handling, literal section layout, constant-materialization policy, and object emission. Study note: this file is especially useful for understanding when the Xtensa assembler synthesizes literal-pool entries automatically.
