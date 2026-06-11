# Research: sources/llvm-project/llvm/test/MC/X86/avx512vaes-att.s

Source group: `group-006980-f5007c6d9c99`
Grouped report: `Docs/researches/groups/group-006980-f5007c6d9c99_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vaes-att.s`
This AT&T-syntax test covers AVX512 VAES encodings for `vaesenc`, `vaesenclast`, `vaesdec`, and `vaesdeclast` in ZMM width. The visible focus is on register and memory-source forms, with extensive displacement boundary checks at stack-relative and indexed large-offset addresses; unlike many other AVX512 tests here, there are no masking or broadcast cases because these mnemonics are tested in their plain EVEX vector forms. Its integration role is to ensure the X86 MC assembler and printer emit the correct EVEX encodings for the VAES opcode family and preserve operand ordering in AT&T syntax. Risks: coverage is intentionally narrow, so masked/VL variants would need separate files if supported. Study note: this file is a clean example of how LLVM isolates opcode-family validation from width/mask complexity when the feature surface is smaller.
