# Research: sources/rust/tests/ui/static/static_sized_requirement.rs

## Purpose
This UI test captures static item semantics, extern item linkage, feature gate handling for `static_sized_requirement`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 1 static. Key names: `static A`. Important attributes/features: `feature(no_core)`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
There is no runtime control flow; compiler behavior is driven by item declarations, attributes, imports, or parser/type-checker input.

## Dependencies
Explicit dependencies/imports: `extern crate minicore`, `use minicore::*`. Crate-level or lint attributes affect compilation: `feature(no_core)`, `no_core`, `crate_type = "lib"`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
