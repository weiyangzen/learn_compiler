# Research: sources/rust/compiler/rustc_infer/src/lib.rs

## Purpose
This is the crate root for `rustc_infer`, the compiler crate that provides low-level type inference functionality. It declares unstable compiler features, documents the crate's role, and exposes the main inference and trait modules.

## Important APIs/Data Structures
The root exposes `pub mod infer` and `pub mod traits`, while keeping `errors` private. Crate attributes enable compiler-internal features such as `extend_one` and set a recursion limit for rustdoc. The documentation describes the crate as handling low-level equality and subtyping operations.

## Control Flow
There is no runtime control flow. Compilation starts here by loading the private `errors` module and the public `infer` and `traits` modules.

## Dependencies
The crate root itself has no `use` dependencies, but the modules it exposes depend heavily on `rustc_middle`, `rustc_data_structures`, `rustc_span`, and other compiler crates.

## Integration Points
Other compiler crates import inference context APIs from `rustc_infer::infer` and obligation/projection helper types from `rustc_infer::traits`. The root-level stability note makes clear that these APIs are compiler-internal and unstable.

## Risks
Changing module visibility here affects downstream compiler crates. Removing feature gates or adjusting the recursion limit can break documentation or compilation before any behavioral tests run.

## Test/Build Signals
The primary signal is whether `rustc_infer` and downstream compiler crates compile. Behavioral signals come from tests under the public modules rather than the root file itself.
