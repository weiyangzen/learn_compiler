# Research: sources/llvm-project/llvm/test/MC/ARM/virtexts-thumb.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/virtexts-thumb.s`
Purpose: Thumb virtualization-extension coverage for `hvc`, `eret`, and the alias equivalence between `eret` and `subs pc, lr, #0`. Important interaction is use of IT blocks to predicate `eret*` because Thumb syntax differs from ARM. Study note: this file ties architectural aliasing directly to identical encodings.
