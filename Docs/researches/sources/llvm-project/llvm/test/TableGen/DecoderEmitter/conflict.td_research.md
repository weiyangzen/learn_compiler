# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/conflict.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/conflict.td`
Purpose: negative test for decode conflicts when two instructions share identical encodings. `A/B` collide for 32-bit reg class, `C/D` collide for 64-bit reg class. Role: requires conflict visualization and final “Decoding conflict encountered” failure. Study note: the pretty-printed bitmask output is part of the contract.
