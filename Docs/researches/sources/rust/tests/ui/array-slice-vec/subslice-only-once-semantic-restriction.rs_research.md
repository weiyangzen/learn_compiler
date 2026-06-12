# Research: sources/rust/tests/ui/array-slice-vec/subslice-only-once-semantic-restriction.rs

## Purpose
This UI test fixture exercises array, slice, vector, indexing, pattern, and const-length semantics in `subslice-only-once-semantic-restriction.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `main`, `RECOVERY_WITNESS`. Array/slice/vector constructs are central: fixed arrays, slices, `Vec`, indexing, repeat syntax, raw slice pointers, or slice patterns depending on the fixture.

## Control Flow
Execution or checking enters `main`, where match expressions drive pattern/type behavior.

## Dependencies
No explicit external crates, feature gates, imports, target restrictions, or compile flags were detected beyond Rust UI harness defaults.

## Integration Points
It integrates with the Rust UI `array-slice-vec` suite through compiletest directives and `//~` annotations.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression; array and slice behavior can shift with const-eval, borrow checking, pattern exhaustiveness, and MIR optimizations.

## Test/Build Signals
Compiletest directives: none detected; compiletest uses default behavior plus inline annotations if any. Inline diagnostic markers: ERROR=3. The expected build signal is matching compiler diagnostics.
