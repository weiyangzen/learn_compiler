# Research: sources/rust/compiler/rustc_session/src/macros.rs

## Purpose
This file provides a small derive-like macro for fieldless enums that need a static list of all variants. It supports compiler option/config enums without requiring hand-maintained variant arrays.

## Important APIs/Data Structures
`AllVariants` is a crate-private trait with `const ALL_VARIANTS: &[Self]`. The `AllVariantsDerive` macro matches a C-style enum declaration and emits an `impl AllVariants` whose slice lists every parsed variant. The macro is re-exported crate-privately as `AllVariants`.

## Control Flow
There is no runtime control flow. At macro expansion time, the macro preserves enum metadata and visibility in the match pattern, ignores variant attributes and optional literal discriminants, and generates a compile-time constant slice.

## Dependencies
The macro depends only on `macro_rules!` and the crate path `$crate::macros::AllVariants`. The crate root enables the `macro_derive` feature needed for this style.

## Integration Points
Enums in the session/config/options layer can derive or invoke this macro to expose all variants for iteration, validation, help output, or consistency checks. Because the trait is crate-private, consumers rely on generated behavior only inside `rustc_session`.

## Risks
The macro only supports no-field enum variants. Adding tuple or struct variants to a caller will fail to match. Because the generated slice follows declaration order, reordering variants can affect user-visible iteration order if downstream code exposes it.

## Test/Build Signals
No direct tests exist here. Build failures in enum users are the main signal, especially macro parse failures or missing `ALL_VARIANTS` implementations.
