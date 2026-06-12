# Research: sources/rust/tests/ui/specialization/dont-drop-upcast-candidate.rs

## Purpose
This UI test captures specialization/default impl selection, drop order and destructors, trait solving for `dont-drop-upcast-candidate`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 1 function, 2 impls, 2 traits. Key names: `trait Foo`, `trait Bar`, `impl Bar for T where dyn Foo: Unsize<dyn Bar>`, `impl Bar for ()`, `function main`. Important attributes/features: `feature(unsize)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. The body is compact and exists mainly to trigger type checking, borrow checking, linting, or code generation on the contained expressions. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::marker::Unsize`, `use std::ops::Deref`. Crate-level or lint attributes affect compilation: `feature(unsize)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 1 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 1 inline expected-diagnostic marker(s), including `^ ERROR conflicting implementations of trait \`Bar\` for type \`()\``. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
