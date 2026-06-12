# Research: sources/rust/compiler/rustc_target/src/asm/loongarch.rs

## Purpose
Defines LoongArch inline assembly register classes, register aliases, supported operand types, diagnostics for reserved registers, and output formatting.

## Important APIs/Data Structures
- `LoongArchInlineAsmRegClass`: `reg` for general-purpose registers and `freg` for floating-point registers.
- `LoongArchInlineAsmReg`: generated register enum with ABI aliases such as `$ra`, `$a0`-`$a7`, `$t*`, `$s*`, `$fa*`, `$ft*`, and `$fs*`.
- `supported_types`: `reg` accepts integer and float scalar types, with `I64/F64` only on `LoongArch64`; `freg` accepts `F16/F32` under feature `f` and `F64` under feature `d`.

## Control Flow
`def_reg_class!` and `def_regs!` generate parsing, class lookup, validation, and allocation-map filling. The only hand-written runtime path is `emit`, which writes the canonical name. Register validation rejects zero, TLS, stack pointer, ABI-reserved, frame pointer, and LLVM-internal registers.

## Dependencies
Uses `std::fmt`, `rustc_span::Symbol`, and shared asm definitions from `super`. Reserved-register comments reference LLVM LoongArch register info as the source of policy.

## Integration Points
`asm/mod.rs` dispatches `InlineAsmArch::LoongArch32` and `LoongArch64` to this module for register/class parsing, validation, supported types, and allocatable-register maps. Clobber ABI handling in `asm/mod.rs` also names LoongArch caller-clobbered registers from this enum.

## Risks
The ABI alias set and reserved set must stay aligned with LLVM and LoongArch ABI rules. `reg` accepting float scalar types relies on backend support for moving those values through GPRs. Feature-gated FP type support must match target feature semantics.

## Test/Build Signals
Compilation validates macro-generated dispatch. Useful tests include parsing aliases, rejecting reserved registers, checking `LoongArch32` versus `LoongArch64` type acceptance, and clobber ABI output.
