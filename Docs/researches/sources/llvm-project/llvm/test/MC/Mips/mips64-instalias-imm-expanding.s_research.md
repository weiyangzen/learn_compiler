# Research: sources/llvm-project/llvm/test/MC/Mips/mips64-instalias-imm-expanding.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64-instalias-imm-expanding.s`
Purpose: exhaustive MC alias-expansion test for MIPS64 immediates across `add/addi`, `addu/addiu`, bitwise ops, `nor`, `slt/slti`, and `sltu/sltiu`.
Important symbols/configuration: `llvm-mc -triple mips64el-unknown-linux -show-encoding -print-imm-hex`; `FileCheck` asserts exact expansion sequences and encodings. Patterns cover 16-bit, 32-bit, and 64-bit immediates, sign extension, and expression folding like `~(...)`.
Dependencies/integration: exercises assembler constant materialization (`lui`, `ori`, `addiu`, `dsll`, `dsrl32`) and pseudo lowering rules, including temporary register use (`$1`/`$at`) versus destination-register materialization in 3-operand forms.
Risks: very brittle by design; output formatting/alignment changes or alias strategy changes will break it. Several `FIXME` comments document knowingly inefficient expansions for large 64-bit immediates.
Study notes: good map of current lowering heuristics: small signed immediates prefer `addi/addiu/slti/sltiu`; zero-extended 16-bit masks use `andi/ori/xori`; larger constants are synthesized piecewise.
