# Research: sources/llvm-project/llvm/test/MC/X86/x86_64-encoding.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/X86/x86_64-encoding.s`
This is a targeted encoding suite for 64-bit-only or 64-bit-sensitive cases: CRC32 register-width forms, `movd/movq` MMX crossings, SHA instructions, `fxsaveq/fxrstorq`, address expressions with `riz/eiz`, `movabs*`, segment overrides, and some alias-sensitive forms like `pinsrw` with `%rcx`. It depends on `llvm-mc --show-encoding`, and its role is to pin specific bytes for historically fragile encodings rather than cover the whole ISA surface. Risks are concentrated around width inference and address-expression canonicalization. Study note: this file is useful when debugging exact REX/address-size prefix choices.
