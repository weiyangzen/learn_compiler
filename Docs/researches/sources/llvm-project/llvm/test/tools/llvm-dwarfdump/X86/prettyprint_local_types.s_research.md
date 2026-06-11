# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/prettyprint_local_types.s

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/prettyprint_local_types.s`
Purpose: verifies local struct types are printed correctly for variables found by name filtering. Important structure is `foo()` with outer variable `a` of local type `A`, then a lexical block containing `x` and variable `b` of local type `B`. Dependencies are `llvm-mc` and `llvm-dwarfdump --name=a --name=b`; integration role is pretty-printing of local/nested type references. Risk: depends on local-scope DIE traversal and name-filter output order.
