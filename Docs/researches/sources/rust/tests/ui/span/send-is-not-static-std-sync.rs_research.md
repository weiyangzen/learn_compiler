# Research: sources/rust/tests/ui/span/send-is-not-static-std-sync.rs

## Purpose
This UI test captures static item semantics, diagnostic span precision, drop order and destructors for `send-is-not-static-std-sync`. The leading source comment states: basic tests to see that certain "obvious" errors are caught by these types no longer requiring `'static` (RFC 458) It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 6 functions, 1 impl, 1 trait. Key names: `function mutex`, `function rwlock`, `function channel`, `function main`, `trait Fake`, `function use_mut`, `function use_ref`, `impl Fake for T`. Important attributes/features: `allow(dead_code)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `mutex`, `rwlock`, `channel`, `use_mut`, `use_ref`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::sync::{Mutex, RwLock, mpsc}`. Crate-level or lint attributes affect compilation: `allow(dead_code)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 6 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 6 inline expected-diagnostic marker(s), including `ERROR cannot move out`, `^^ ERROR \`z\` does not live long enough`, `ERROR cannot move out`, `^^ ERROR \`z\` does not live long enough`, `ERROR cannot move out`, `^^ ERROR \`z\` does not live long enough`.
