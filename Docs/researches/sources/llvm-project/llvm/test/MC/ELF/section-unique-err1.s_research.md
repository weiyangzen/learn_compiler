# Research: sources/llvm-project/llvm/test/MC/ELF/section-unique-err1.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/section-unique-err1.s`
Purpose: negative test for `unique` section syntax requiring an absolute numeric ID. Dependency is `llvm-mc` parser diagnostics; risk is accepting non-constant expressions and corrupting ELF unique-section bookkeeping.
