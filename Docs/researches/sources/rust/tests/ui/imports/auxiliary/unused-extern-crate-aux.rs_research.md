# Research: sources/rust/tests/ui/imports/auxiliary/unused-extern-crate-aux.rs

## Purpose

`sources/rust/tests/ui/imports/auxiliary/unused-extern-crate-aux.rs` is a auxiliary support Rust compiler UI test focused on auxiliary crate or module source used by import/name-resolution UI tests. It has 16 lines and 207 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup, dyn compatibility, object-safety checks, trait object projection. No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `f`, `foo`; impl: `Trait`; mod: `inner`; trait: `Trait`. Important attributes include `deny(dead_code)`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

the named functions `f`, `foo` are type-checked even when the test has no meaningful runtime path. the resolver builds module/import namespaces, expands any glob imports, then checks ambiguity or visibility at use sites. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on other UI tests consume this file as an auxiliary crate or module source. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup, dyn compatibility, object-safety checks, trait object projection, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/imports/auxiliary/unused-extern-crate-aux.rs` through compiletest, for example with `./x.py test tests/ui/imports/auxiliary/unused-extern-crate-aux.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
