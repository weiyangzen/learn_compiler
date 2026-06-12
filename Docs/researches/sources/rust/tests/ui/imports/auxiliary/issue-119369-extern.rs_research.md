# Research: sources/rust/tests/ui/imports/auxiliary/issue-119369-extern.rs

## Purpose

`sources/rust/tests/ui/imports/auxiliary/issue-119369-extern.rs` is a auxiliary support Rust compiler UI test focused on auxiliary crate or module source used by import/name-resolution UI tests. It has 2 lines and 35 bytes, with local coverage centered on import resolution, glob import ambiguity, visibility and name lookup. No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares No named Rust items are declared; the file mainly exercises syntax, imports, attributes, or compiler diagnostics at module scope. Important attributes include none found in the source file. Relevant imports are `std::vec`, `std::hash::Hash`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

module loading and compile-time checking are the main flow; there is no significant runtime execution path. the resolver builds module/import namespaces, expands any glob imports, then checks ambiguity or visibility at use sites. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `std::vec`, `std::hash::Hash`; other UI tests consume this file as an auxiliary crate or module source. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/imports/auxiliary/issue-119369-extern.rs` through compiletest, for example with `./x.py test tests/ui/imports/auxiliary/issue-119369-extern.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
