# Research: sources/llvm-project/llvm/test/MC/AArch64/seh-large-func-multi-epilog.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/seh-large-func-multi-epilog.s`
Purpose: Windows AArch64 SEH test for a very large function split into fragments, with multiple epilog scopes in both the first and later fragments.
Important symbols/configuration: `-triple aarch64-pc-win32`; function `multi_epilog`; uses `.seh_*` directives, huge `.rept 300000`, and checks `.xdata`, `.pdata`, relocations, and decoded unwind bytecode.
Dependencies/integration: exercises fragmenting of unwind info beyond 1 MB, epilog sharing vs non-sharing, `end_c` handling, and runtime-function record emission.
Risks/study notes: this is about unwinder metadata generation, not code execution. The main subtlety is epilogue opcode index reuse across fragments.
