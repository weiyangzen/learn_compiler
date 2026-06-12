# Research: sources/rust/tests/ui/nll/user-annotations/patterns.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Test that various patterns also enforce types. It stresses normalization while computing NLL region constraints and diagnostics.

## Important APIs/Data Structures
1 `trait` item(s): `Indirect`; 4 `struct` item(s): `Single`, `StaticU32`, `Single2`, `Double`; 1 `impl` block(s); 19 `fn` item(s): `variable_no_initializer`, `tuple_no_initializer`, `ref_with_ascribed_static_type`, `ref_with_ascribed_any_type`, `struct_no_initializer`, `struct_no_initializer_must_normalize`, `variable_with_initializer`, `underscore_with_initializer`, `issue_47184`, `pair_underscores_with_initializer`, `pair_variable_with_initializer`, `struct_single_field_variable_with_initializer`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 20 error. Representative markers: L6: `//~ ERROR`; L14: `//~ ERROR`; L20: `//~ ERROR`; L39: `//~ ERROR`. Additional markers continue through the file.
