# Research: sources/rust/src/tools/clippy/tests/ui/clone_on_ref_ptr.rs
## Purpose
This file is a Clippy UI test fixture covering `clippy::clone_on_ref_ptr`, `clippy::needless_borrow`, `clippy::unnecessary_mut_passed`, `clippy::double_parens`. It contains 100 line(s) and 13 inline diagnostic marker(s), so its value is primarily in preserving the exact source pattern the Clippy harness compiles.

## Important APIs/Data Structures
- functions: `main`, `clone_on_ref_ptr`, `trait_object`, `func`, `issue15741`
- structs: `SomeImpl`
- traits: `SomeTrait`
- impl targets: `SomeImpl`
- macros/proc macros: `try_opt`
- lint attribute surface: `warn(clippy::clone_on_ref_ptr)`, `allow(clippy::needless_borrow, clippy::unnecessary_mut_passed)`, `allow(clippy::double_parens)`

## Control Flow
- `match` arm selection
- `for` iteration
- `let` bindings and local expression probes
- explicit return paths
- inline compiletest diagnostic anchors (`//~`)

## Dependencies
- import `std::rc::{Rc, Weak as RcWeak}`
- import `std::sync::{Arc, Weak as ArcWeak}`
- import `std::rc::Rc`
- import `std::rc::{Rc, Weak}`
- import `std::sync::atomic::{AtomicU32, Ordering}`

## Integration Points
- Runs under Clippy compiletest as a UI fixture; lint expectations are encoded in attributes and inline annotations.
- Exercises Clippy lint registration and diagnostic generation for `clippy::clone_on_ref_ptr`, `clippy::needless_borrow`, `clippy::unnecessary_mut_passed`, `clippy::double_parens`.

## Risks
- Diagnostic span drift is the main maintenance risk because inline `//~` annotations must continue to line up with lint output.

## Test/Build Signals
- crate attribute `#![warn(clippy::clone_on_ref_ptr)]`
- 13 inline diagnostic expectation anchor(s)

