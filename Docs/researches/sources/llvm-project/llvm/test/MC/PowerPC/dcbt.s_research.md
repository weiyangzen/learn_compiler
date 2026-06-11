# Research: sources/llvm-project/llvm/test/MC/PowerPC/dcbt.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/dcbt.s`
Checks operand-order aliasing for `dcbt`/`dcbtst`: server-style default syntax vs `-mcpu=a2` embedded-style syntax. Same encodings must be reached from different textual operand orders, so this is a parser/pretty-printer compatibility test.
