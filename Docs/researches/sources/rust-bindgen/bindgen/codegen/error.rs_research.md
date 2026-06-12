# Research: sources/rust-bindgen/bindgen/codegen/error.rs

## Purpose
`error.rs` defines the small error type used by bindgen codegen when generation cannot safely produce Rust for a requested construct.

## Important APIs/Data Structures
- `Error` variants cover missing opaque layout, opaque template instantiation, unsupported ABI, and target pointer-size mismatch.
- `InvalidPointerSize` stores the type name, observed type size, and target pointer size.
- `fmt::Display` converts each variant into a human-readable diagnostic.
- `impl std::error::Error` integrates the type with standard error handling.
- `Result<T>` aliases `std::result::Result<T, Error>` for codegen modules.

## Control Flow
Codegen paths return `Result<T>` and construct an `Error` when they encounter an unsupported or unsafe generation case. Display formatting is selected by pattern matching on the variant and includes the relevant ABI or pointer-size detail when available.

## Dependencies
- Uses only `std::error` and `std::fmt`.
- The variants are consumed by other codegen modules that need to abort generation with structured reasons.

## Integration Points
- Opaque type and template handling code can report why a binding cannot be emitted.
- ABI selection logic can reject calling conventions not supported by the configured Rust target.
- Pointer-size validation ties generated pointer wrapper types to target layout information.

## Risks
- The enum is crate-private, so downstream users receive these messages through higher-level bindgen errors rather than matching variants directly.
- Errors are intentionally coarse; adding new codegen failure modes may require new variants to avoid ambiguous diagnostics.
- Display strings are user-facing enough that changes can affect tests or diagnostics expectations.

## Test/Build Signals
- Build signal is successful use of the `Result` alias across codegen modules.
- Tests that trigger unsupported ABI, opaque template, or pointer-size cases should surface these display messages through bindgen generation failures.
