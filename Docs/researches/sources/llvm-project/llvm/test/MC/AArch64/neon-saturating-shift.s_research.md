# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-saturating-shift.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-saturating-shift.s`
Purpose: checks variable-count saturating shifts `sqshl` and `uqshl` across all standard integer lane sizes. Important symbols are the same arrangement grid and signed/unsigned split; config is `+neon`. Integration role is the base saturating variable-shift coverage upon which rounding variants build; risk is no diagnostics for invalid vector kinds. Study note: the encoding differs from `sshl/ushl` mainly by the saturation control bits, making side-by-side comparison instructive.
