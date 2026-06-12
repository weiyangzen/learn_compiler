# Research: sources/rust/tests/ui/eii/errors.rs

## Purpose
This UI test exercises extern item implementations (EII), including declarations, implementations, privacy, defaults, statics, linking, and type checking. The file-specific focus is `errors.rs` (errors). It carries expected diagnostics such as `ERROR `#[eii_declaration(...)]` is only valid on macros`, `ERROR `#[eii_declaration(...)]` expects a list of one or two elements`, `ERROR expected this argument to be "unsafe"`, plus 2 more.

## Important APIs/Data Structures
- Functions/methods: `hello`, `other`.
- Macros: `foo`, `bar`.
- Constants/statics: `const Y`.
- Feature gates: `extern_item_impls`, `decl_macro`, `rustc_attrs`, `eii_internals`.
- Attributes/directives in code: `eii_declaration`, `rustc_builtin_macro`, `foo`.
- Expected diagnostics: `ERROR `#[eii_declaration(...)]` is only valid on macros`, `ERROR `#[eii_declaration(...)]` expects a list of one or two elements`, `ERROR expected this argument to be "unsafe"`, `ERROR `#[foo]` is only valid on functions and statics`, `ERROR `#[foo]` expected no arguments or a single argument: `#[foo(default)]``.

## Control Flow
- The flow is organized through helper functions such as `hello`, `other`, with compiletest invoking the crate as directed by the header annotations.
- Negative-path behavior is explicit: 5 diagnostic marker(s) identify where compilation must fail or warn.
- The file contains 4 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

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
- Expected diagnostics are part of the pass condition: 5 marker(s) are present.
- The source has 43 line(s), so review should focus on the local regression rather than broad project behavior.
