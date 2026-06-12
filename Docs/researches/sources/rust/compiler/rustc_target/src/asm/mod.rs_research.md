# Research: sources/rust/compiler/rustc_target/src/asm/mod.rs

## Purpose
Centralizes Rust inline assembly target metadata. It defines architecture selection, register and register-class wrapper enums, supported operand type representation, macro helpers for per-target register files, allocation-map construction, register overlap dispatch, and clobber ABI parsing.

## Important APIs/Data Structures
- `ModifierInfo`: describes template modifier suggestions.
- `def_reg_class!`, `def_regs!`, and `types!`: shared macros used by architecture files to define classes, registers, validation filters, and supported type lists.
- `InlineAsmArch`: asm architecture abstraction derived from `spec::Arch`.
- `InlineAsmReg`, `InlineAsmRegClass`, and `InlineAsmRegOrRegClass`: cross-architecture wrappers with parsing, validation, emission, class lookup, type support, and overlap dispatch.
- `InlineAsmType`: scalar/vector operand types with size and display helpers.
- `InlineAsmClobberAbi`: accepted clobber ABI names and their caller-clobbered register lists.

## Control Flow
`InlineAsmArch::from_arch` maps target specs to asm architectures. Parsing first selects the architecture, then delegates to the target module. Validation and emission use enum dispatch. `allocatable_registers` creates a class map from the target module and fills it through generated validation-aware helpers. `InlineAsmClobberAbi::parse` matches ABI names per architecture and target details, then `clobbered_regs` returns static register slices.

## Dependencies
Depends on `rustc_abi::Size`, `rustc_data_structures` maps/sets, stable hashing and encoding macros, `rustc_span::Symbol`, and target specs such as `Arch`, `CfgAbi`, `RelocModel`, and `Target`. It imports every per-architecture asm module.

## Integration Points
This is the public inline asm metadata surface used by frontend validation, diagnostics, codegen fallback emission, and clobber ABI processing. Architecture modules supply local data; this module supplies uniform dispatch.

## Risks
Wrapper dispatch must stay exhaustive when adding targets. Clobber lists encode ABI policy and partial-register limitations; incorrect entries can silently miscompile inline asm. `allocatable_registers` is currently noted as unused but needed for external assembler fallback, so it can regress unnoticed without targeted tests.

## Test/Build Signals
Compilation catches many enum and macro inconsistencies. UI tests should cover register/class parsing, modifier suggestions, feature-gated operand types, overlap conflicts, and clobber ABI acceptance/rejection across representative targets.
