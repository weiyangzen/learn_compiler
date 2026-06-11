# Research: sources/llvm-project/llvm/test/tools/llvm-ml/extern.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/extern.asm`
Purpose: tests `extern`/`extrn` declarations and typed symbol use in 32-bit and 64-bit modes. Important symbols/configuration: external data/proc symbols with `dword`, `word`, and `proc` types; expected `.extern` directives and typed memory operands. Dependencies/integration: front-end type info feeds operand-size inference and RIP-relative lowering on x64. Risks/study notes: proc vs data externs are semantically distinct in later call/jmp tests.
