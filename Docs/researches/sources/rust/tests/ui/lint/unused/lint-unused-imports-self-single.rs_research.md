# Research: sources/rust/tests/ui/lint/unused/lint-unused-imports-self-single.rs

## Purpose
Targets unused-code lint behavior, including warning placement, span selection, macro interactions, and machine-applicable suggestions. Inline expectation comments mark the diagnostics that make the test meaningful. The filename topic is `lint unused imports self single`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; lint attributes `deny(unused_imports)`, `allow(unreachable_code)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
imports `std::collections::{HashMap, self as coll}`, `std::io::{self as std_io}`, `std::sync::{Mutex, self as std_sync}`, `std::sync::{mpsc::{self as std_sync_mpsc, Sender}}`, `std::collections::{hash_map::{self as std_coll_hm, Keys}}`, `std::borrow::{self, Cow}`.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. Inline `//~` annotations bind diagnostics to specific spans in compiletest. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Diagnostic wording or span changes can require expectation updates even when compiler behavior remains correct. Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: run-rustfix. inline diagnostics: ERROR=6.

## Source-Derived Notes
- Lint/topic tokens seen in source: `unused`, `unused_imports`, `unreachable_code`.
- Macro calls present: `todo`.
