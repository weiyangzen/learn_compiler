# Research: sources/llvm-project/llvm/test/DebugInfo/X86/asm-macro-line-number.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/asm-macro-line-number.s`
Purpose: regression test for `llvm-mc -g` line table emission through nested `.macro` expansion with preprocessor `#line` remapping. Important symbols are `return`, `return2`, `function`, and `function2`; the `CHECK` lines assert both `movl` and `retl` inherit caller source line `reduced.S:8/43`, not macro-definition lines from `macros.h`. Dependencies are MC asm parsing plus FileCheck text matching. Risk/study note: this is brittle to `.loc` formatting, but it isolates a real integration point between macro expansion and debug location tracking.
