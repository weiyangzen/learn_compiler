# Research: sources/llvm-project/llvm/test/MC/ELF/weakref-plt.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/weakref-plt.s`
Purpose: checks that `.weakref bar,foo` makes `bar@PLT` reference the weak undefined target symbol `foo`. This is a small aliasing/relocation contract test.
