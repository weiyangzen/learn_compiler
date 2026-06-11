# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_ldsdir_err.s

Source group: `group-006765-dfda7ce0192c`
Grouped report: `Docs/researches/groups/group-006765-dfda7ce0192c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_ldsdir_err.s`
Purpose: negative assembler coverage for invalid `lds_param_load` interpolation attributes on GFX11. It focuses narrowly on rejecting out-of-range attribute numbers.

Important symbols/configuration: `RUN:` uses `not llvm-mc ... -filetype=null` and checks stderr with `FileCheck`. Every case uses `attr33.*`, and each expected diagnostic is `error: out of bounds interpolation attribute number` at column 21. One line also includes extra wait-style modifiers (`wait_va_vdst:2 wait_vm_vsrc:1`), but the asserted failure remains the attribute-number bound check.

Dependencies: depends on the AMDGPU operand parser recognizing `lds_param_load`, attribute syntax, and emitting stable error text/location before any later validation stage. FileCheck’s fixed column expectation means token positioning is part of the contract.

Integration role: this is a narrow regression test ensuring attribute bounds are enforced consistently across component suffixes and regardless of trailing modifiers. It guards parser validation for a new GFX11-specific instruction family.

Risks: very specific to one invalid boundary (`33`); it does not demonstrate the valid maximum directly, though the companion positive file implies `attr32` is accepted. Fixed-column diagnostics can become noisy if formatting or parser tokenization changes.

Study notes: together with the positive `lds_param_load` cases in the sibling file, this establishes the visible attribute domain as `attr0` through `attr32`, with `.x/.y/.z/.w` components parsed independently after the attribute-number check.
