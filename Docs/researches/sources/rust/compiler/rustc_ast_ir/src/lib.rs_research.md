# Research: sources/rust/compiler/rustc_ast_ir/src/lib.rs

## Purpose
This file provides small IR-neutral type definitions shared by `rustc_ast` and related IR crates. It defines primitive integer/float type enums, mutability/movability/pinnedness helpers, and exports visitor utilities.

## Important APIs/Data Structures
- `IntTy` and `UintTy` enumerate signed and unsigned integer types, including pointer-width-dependent `isize`/`usize`.
- `FloatTy` enumerates `f16`, `f32`, `f64`, and `f128`.
- `Movability` distinguishes coroutine/closure movability and self-reference behavior.
- `Mutability` exposes string helpers for references, raw pointers, and diagnostics plus `invert`, `is_mut`, and `is_not`.
- `Pinnedness` records pinned versus non-pinned binding state and renders prefixes based on mutability.
- `pub mod visit` exposes the visitor result abstraction and walking macros.

## Control Flow
Each primitive type enum maps to display names and bit widths through direct matches. Pointer-sized types return `None` from `bit_width` and can be normalized to concrete widths through `normalize`. Signed and unsigned integer enums convert to each other with `to_unsigned` and `to_signed`. Nightly builds additionally derive rustc serialization/stable-hash traits and expose symbol-name methods.

## Dependencies
The file depends on `std::fmt` unconditionally. Under the `nightly` feature it uses `rustc_macros` derive macros and `rustc_span::{Symbol, sym}`.

## Integration Points
AST literal and type code can re-export or use these primitive type enums without duplicating definitions. Pretty-printers and diagnostics use string helper methods. Type IR crates can share visitor machinery through the `visit` module.

## Risks
`normalize` assumes only 16-, 32-, and 64-bit pointer widths and uses `unreachable!` otherwise. Adding a primitive type requires coordinated updates to name, symbol, bit-width, debug, and conversion methods. Feature-gated derives must remain consistent with the manifest's `nightly` dependencies.

## Test/Build Signals
No local tests are present. Builds with and without the `nightly` feature are important. Downstream AST/type IR code and literal formatting tests exercise enum names and conversions.
