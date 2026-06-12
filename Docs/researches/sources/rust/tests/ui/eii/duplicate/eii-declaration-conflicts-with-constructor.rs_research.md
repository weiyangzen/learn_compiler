# Research: sources/rust/tests/ui/eii/duplicate/eii-declaration-conflicts-with-constructor.rs

## Purpose
This UI test checks duplicate-name handling, duplicate symbols, repeated parameters, derive interactions, or overlapping inherent impl detection. The file-specific focus is `eii-declaration-conflicts-with-constructor.rs` (eii declaration conflicts with constructor). It carries expected diagnostics such as `ERROR the name `Foo` is defined multiple times`, `ERROR the name `Bar` is defined multiple times`.

## Important APIs/Data Structures
- Types/traits/unions: `Foo`, `Bar`.
- Functions/methods: `Foo`, `Bar`, `main`.
- Feature gates: `extern_item_impls`.
- Attributes/directives in code: `eii`.
- Expected diagnostics: `ERROR the name `Foo` is defined multiple times`, `ERROR the name `Bar` is defined multiple times`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 2 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates name resolution, symbol generation, namespace collision checks, derive expansion, and inherent-impl overlap detection.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- namespace or symbol collision tests can be affected by resolver, macro expansion, or mangling changes.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 2 marker(s) are present.
- The source has 17 line(s), so review should focus on the local regression rather than broad project behavior.
