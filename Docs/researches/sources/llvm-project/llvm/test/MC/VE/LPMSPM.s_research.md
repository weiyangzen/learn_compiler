# Research: sources/llvm-project/llvm/test/MC/VE/LPMSPM.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/LPMSPM.s`
Minimal test for `lpm` and `spm`, moving to/from processor mode/state registers. Role is locking down single-register privileged instructions. Risk is low but these are easy to regress during table refactors because they are tiny opcode islands.
