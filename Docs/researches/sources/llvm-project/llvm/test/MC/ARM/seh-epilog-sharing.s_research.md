# Research: sources/llvm-project/llvm/test/MC/ARM/seh-epilog-sharing.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/seh-epilog-sharing.s`
SEH test focused on multiple epilogues and opcode sharing across scopes. `func1` demonstrates reuse of identical epilogue opcode sequences even with different conditions; `func2` demonstrates sharing with prologue tails and partial reuse across distinct epilogues. Study note: this file models the deduplication/indexing behavior in xdata rather than simple packed/unpacked classification.
