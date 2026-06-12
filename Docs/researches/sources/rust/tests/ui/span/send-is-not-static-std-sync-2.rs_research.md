# Research: sources/rust/tests/ui/span/send-is-not-static-std-sync-2.rs

## Purpose
This UI test captures static item semantics, diagnostic span precision for `send-is-not-static-std-sync-2`. The leading source comment states: basic tests to see that certain "obvious" errors are caught by these types no longer requiring `'static` (RFC 458) It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 4 functions. Key names: `function mutex`, `function rwlock`, `function channel`, `function main`. Important attributes/features: `allow(dead_code)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `mutex`, `rwlock`, `channel`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
Explicit dependencies/imports: `use std::sync::{Mutex, RwLock, mpsc}`. Crate-level or lint attributes affect compilation: `allow(dead_code)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 3 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 3 inline expected-diagnostic marker(s), including `^^ ERROR \`x\` does not live long enough`, `^^ ERROR \`x\` does not live long enough`, `^^^ ERROR \`x\` does not live long enough`.
