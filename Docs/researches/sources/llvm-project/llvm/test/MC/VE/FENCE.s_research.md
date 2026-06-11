# Research: sources/llvm-project/llvm/test/MC/VE/FENCE.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/FENCE.s`
Tests `fencei`, `fencem`, and `fencec` with allowed small immediates. Dependencies are privileged/system instruction parsing and fixed encodings; role is locking down barrier mnemonic forms. Study note: immediate values are semantic submodes encoded in low bytes, not data operands.
