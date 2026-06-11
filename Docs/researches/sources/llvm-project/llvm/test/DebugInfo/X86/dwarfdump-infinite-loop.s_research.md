# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-infinite-loop.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-infinite-loop.s`
Purpose: regression test against infinite recursion while resolving pretty-printed type names in `.debug_info`. The hand-assembled DIE graph models a C++ alias/member-pointer scenario around forward-declared `t1`, typedef-like `t2`, and a formal parameter type chain; lookup starts at offset `0x62`. Dependency is type name rendering in `llvm-dwarfdump --debug-info=<offset>`. Risk: name-resolution recursion bugs can hang tooling even when raw parsing is correct.
