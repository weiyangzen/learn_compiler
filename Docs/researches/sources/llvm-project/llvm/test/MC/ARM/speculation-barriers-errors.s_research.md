# Research: sources/llvm-project/llvm/test/MC/ARM/speculation-barriers-errors.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/speculation-barriers-errors.s`
Negative predication test for speculation-barrier instructions under ARM and Thumb. It proves `csdb`, `ssbb`, `pssbb`, and even `hint`/`dsb` aliases to those barriers must not be conditional or placed under IT-style condition codes. This locks down a subtle parser/semantic rule: these are non-predicable barriers.
