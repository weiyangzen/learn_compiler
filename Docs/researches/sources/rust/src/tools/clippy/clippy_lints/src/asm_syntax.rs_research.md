# Research: sources/rust/src/tools/clippy/clippy_lints/src/asm_syntax.rs

## Purpose
This file implements two restriction lints that enforce consistent x86 inline assembly syntax: `INLINE_ASM_X86_ATT_SYNTAX` and `INLINE_ASM_X86_INTEL_SYNTAX`.

## Important APIs/Data Structures
`AsmStyle` models Intel and AT&T styles, implements `Display`, and uses `Not` to compute the opposite style. `check_asm_syntax` is the shared checker for both lints and both expression-level and global asm.

## Control Flow
For x86 or x86_64 sessions, `check_asm_syntax` inspects `InlineAsmOptions::ATT_SYNTAX` to classify style. If the active style matches the lint's forbidden style, it emits a diagnostic recommending the opposite style. Separate early lint pass implementations inspect `ExprKind::InlineAsm` and `ItemKind::GlobalAsm`.

## Dependencies
It depends on rustc AST inline asm types, early lint APIs, `rustc_target::asm::InlineAsmArch`, spans, and Clippy diagnostic helpers.

## Integration Points
The file declares two separate lint passes so projects can choose either Intel-preferred or AT&T-preferred policy.

## Risks
It only applies to x86/x86_64 inline assembly. It detects syntax option usage, not the semantic correctness of the assembly template. Future inline assembly API changes may affect option inspection.

## Test/Build Signals
Tests should cover `asm!`, `global_asm!`, both syntax options, non-x86 targets, and both lint passes. Compilation verifies current rustc inline asm APIs.
