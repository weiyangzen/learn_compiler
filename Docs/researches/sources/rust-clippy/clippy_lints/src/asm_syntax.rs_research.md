# Research: sources/rust-clippy/clippy_lints/src/asm_syntax.rs

## Purpose
This file implements two restriction lints: `INLINE_ASM_X86_ATT_SYNTAX` and `INLINE_ASM_X86_INTEL_SYNTAX`, enforcing a preferred x86 inline assembly syntax style.

## Important APIs/data structures
`AsmStyle` represents Intel or AT&T style, implements `Display`, and `Not` to name the opposite style. `check_asm_syntax` contains shared detection logic. Two early lint passes handle Intel and AT&T preferences.

## Control flow
`check_asm_syntax` first ensures the session assembly architecture is x86 or x86_64, derives style from `InlineAsmOptions::ATT_SYNTAX`, and emits a help message if the current style matches the lint's forbidden style. Each pass checks both inline assembly expressions and `global_asm` items.

## Dependencies
It depends on rustc AST inline assembly forms, session `asm_arch`, `InlineAsmArch`, and early lint diagnostics.

## Integration points
The two lint passes are registered separately so users can choose either policy.

## Risks
The lint is architecture-gated and ignores non-x86 targets. It reports style only, not assembly semantic correctness.

## Test/build signals
UI tests should compile under x86/x86_64 conditions and cover both `asm!` and `global_asm!` style options.
