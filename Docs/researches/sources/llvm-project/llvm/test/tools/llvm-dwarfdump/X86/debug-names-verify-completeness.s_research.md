# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-completeness.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug-names-verify-completeness.s`
- Purpose/role: text-output counterpart to the completeness test, expecting one diagnostic per missing name-bearing DIE.
- Key points: visible DIE forms cover block-address locations, loclist-based locations, TLS ops, linkage names, anonymous namespace handling, and entry-PC/high-PC cases. Good study material for what `llvm-dwarfdump` considers index-worthy names.
