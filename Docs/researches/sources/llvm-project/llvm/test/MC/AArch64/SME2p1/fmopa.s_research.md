# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmopa.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmopa.s`
Positive encoding/disassembly coverage for half-precision `fmopa` under `+sme-f16f16`. Key symbols are the matrix operands `za0.h`/`za1.h`, two masking predicates, and unrestricted `z` sources; the file uses varied predicate combinations and register numbers to spread coverage across opcode fields. Risk is that only `.h` element type is shown, so any future `.s`/other variants would need separate tests.
