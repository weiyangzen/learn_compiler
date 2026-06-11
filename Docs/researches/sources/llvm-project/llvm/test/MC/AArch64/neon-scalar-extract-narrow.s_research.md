# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-extract-narrow.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-extract-narrow.s`
Purpose: validates scalar narrowing extract forms `sqxtun`, `sqxtn`, and `uqxtn`. Important symbols are signed-to-unsigned, signed-to-signed, and unsigned narrowing paths across `h->b`, `s->h`, and `d->s`. Integration role is scalar narrowing/saturation coverage parallel to wider vector misc tests; risk is minimal operand diversity. Study note: the three mnemonics differ only in saturation/sign semantics, so this file is useful for recognizing that naming scheme.
