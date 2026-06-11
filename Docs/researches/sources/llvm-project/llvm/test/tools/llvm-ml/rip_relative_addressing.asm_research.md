# Research: sources/llvm-project/llvm/test/tools/llvm-ml/rip_relative_addressing.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/rip_relative_addressing.asm`
Purpose: tests how symbol references become memory operands and when x64 uses RIP-relative addressing. Important symbols/configuration: plain symbol loads, bracketed forms, symbol+constant expressions, pure numeric address `[4]`, indexed form `[foo+ebx]`, labels vs typed variables, and explicit `dword ptr`. Dependencies/integration: symbol-kind/type inference plus target-specific addressing lowering. Risks/study notes: `bar:` and `t8:` behave differently from typed `foo DWORD 28`, showing that bare labels are not always auto-RIP-relativized the same way.
