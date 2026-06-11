# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/repl128vei.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/repl128vei.s`
Purpose: tests element replication from the low 128-bit half via `xvrepl128vei.{b,h,w,d}`. Role: protects a width-sensitive immediate lane-selector family. Study note: the differing maximum index by width is one reason this family appears in the invalid-immediate suite.
