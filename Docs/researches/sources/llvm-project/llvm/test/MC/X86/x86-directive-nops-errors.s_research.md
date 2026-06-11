# Research: sources/llvm-project/llvm/test/MC/X86/x86-directive-nops-errors.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86-directive-nops-errors.s`
This is a negative test for the `.nops` directive’s “maximum nop size” parameter. It asserts that sizes `3/4/5/15` are rejected on i386, and that `15` is also rejected on x86_64 in this configuration. The dependency is just `not llvm-mc ... | FileCheck`, and the integration role is directive validation rather than encoder correctness. Risk is narrow but important: if the legal-size table changes, these diagnostics must move with it.
