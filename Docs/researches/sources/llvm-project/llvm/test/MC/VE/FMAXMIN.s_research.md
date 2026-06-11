# Research: sources/llvm-project/llvm/test/MC/VE/FMAXMIN.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/FMAXMIN.s`
Covers scalar FP max/min (`fmax.d/s`, `fmin.d/s`) with immediate and register source combinations. Role is ensuring max/min opcode split and precision suffix handling. Study note: `fmin` encodings set a variant bit on top of `fmax`.
