# Research: sources/llvm-project/llvm/test/MC/ARM/fconst.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fconst.s`
Purpose: checks ARM alias parsing from `fconsts`/`fconstd` into canonical `vmov.f32`/`vmov.f64` immediates, including conditional forms. Important configuration is `-mcpu=cortex-a8 -triple armv7-apple-darwin -show-encoding`; visible symbols are the aliased mnemonics and expected encodings. Integration role is assembler alias lowering plus immediate decoding; study note: this file documents the 8-bit FP immediate mapping by example rather than by tables.
