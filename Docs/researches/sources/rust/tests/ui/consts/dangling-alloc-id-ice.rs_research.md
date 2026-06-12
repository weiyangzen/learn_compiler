# Research: sources/rust/tests/ui/consts/dangling-alloc-id-ice.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `dangling-alloc-id-ice` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 18 lines and item counts of const: 1, fn: 1, union: 1.

## Important APIs/data structures
- declares `union Foo`
- declares constant `FOO`
- declares function `main`

## Control flow
- try/desugaring or question-mark propagation
- unsafe operations inside const/static evaluation
- top-level `main` anchors runtime assertions or compiletest reachability
- constant initializers force compile-time evaluation
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- compiletest directive `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`
- compiletest directive `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*A(LLOC)?[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`
- compiletest directive `normalize-stderr: "HEX_DUMP\s*\n\s*HEX_DUMP" -> "HEX_DUMP"`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 1 inline expected-error annotations
- unsafe code paths can change when CTFE validity or UB checks evolve
- validity/UB expectations are tightly coupled to interpreter rules

## Test/build signals
- directives: `normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `normalize-stderr: "([0-9a-f][0-9a-f] |╾─*A(LLOC)?[0-9]+(\+[a-z0-9]+)?(<imm>)?─*╼ )+ *│.*" -> "HEX_DUMP"`; `normalize-stderr: "HEX_DUMP\s*\n\s*HEX_DUMP" -> "HEX_DUMP"`
- inline diagnostic annotations: `1`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
