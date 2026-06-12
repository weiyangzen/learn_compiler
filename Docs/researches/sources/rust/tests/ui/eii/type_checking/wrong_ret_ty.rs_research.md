# Research: sources/rust/tests/ui/eii/type_checking/wrong_ret_ty.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `wrong_ret_ty.rs` (wrong ret ty). It carries expected diagnostics such as `ERROR function `other` has a type that is incompatible with the declaration`.

## Important APIs/Data Structures
- Functions/methods: `other`, `main`.
- Macros: `foo`.
- Feature gates: `extern_item_impls`, `decl_macro`, `rustc_attrs`, `eii_internals`.
- Attributes/directives in code: `eii_declaration`, `rustc_builtin_macro`, `foo`.
- Expected diagnostics: `ERROR function `other` has a type that is incompatible with the declaration`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.
- The file contains 1 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- compile flags from the source header: `compile-flags: --crate-type rlib`.
- requires feature gates `extern_item_impls`, `decl_macro`, `rustc_attrs`, `eii_internals`.

## Integration Points
- Integrates unstable EII attribute expansion, extern item declaration matching, privacy, type checking, symbol/linkage behavior, and compiletest cross-crate setup.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- EII is unstable, so attribute syntax, generated item naming, privacy, and linking behavior are high-churn areas.

## Test/Build Signals
- Compiletest directives visible in the source: `compile-flags: --crate-type rlib`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 23 line(s), so review should focus on the local regression rather than broad project behavior.
