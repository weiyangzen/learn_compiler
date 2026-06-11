# Research: sources/llvm-project/llvm/test/tools/llvm-ml/architecture_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/architecture_errors.asm`
Purpose: negative counterpart ensuring 64-bit registers are rejected in 32-bit mode. Important symbols/configuration: same `xor rax, rax`, run under default/`-m32`, expects precise error text. Dependencies/integration: validates front-end architecture checks across both `llvm-ml` and `llvm-ml64 -m32`. Risks/study notes: confirms command-line mode overrides take precedence over executable name.
