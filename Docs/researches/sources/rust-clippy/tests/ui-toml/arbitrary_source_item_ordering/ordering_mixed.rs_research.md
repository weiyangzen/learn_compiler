# Research: sources/rust-clippy/tests/ui-toml/arbitrary_source_item_ordering/ordering_mixed.rs

## Purpose
Test fixture source for arbitrary_source_item_ordering configuration variants and source-order expectations. The file is intentionally small and shaped to trigger, suppress, or document a specific Clippy diagnostic expectation in the UI harness.

## Important APIs/Data Structures
Important items detected: BEFORE, AFTER, ZNAKE_CASE, SNAKE_CASE, BasicEmptyTrait, CloneSelf, clone_self, EnumOrdered, EnumUnordered, EnumUnorderedAllowed. Attributes/imports are part of the test surface because Clippy reads lint levels, crate metadata, editions, and source spans from them.

## Control Flow
The control flow is whatever minimal Rust program or module structure the fixture needs. `main`, `lib`, module declarations, unsafe blocks, async functions, impl blocks, or expressions are arranged so the UI runner can compare emitted diagnostics against expected output.

## Dependencies
Depends on the surrounding test harness, Cargo manifest/config files in the same fixture directory, and Clippy/rustc lint behavior. Local imports include: std::rc::Rc, std::sync::{Arc, Barrier, RwLock}, std::rc::Weak.

## Integration Points
Integrated through `tests/compile-test.rs`, which discovers UI, UI-cargo, UI-toml, and internal tests and executes them with the configured Clippy driver. Neighboring `.stderr`, `.fixed`, `.toml`, and `Cargo.toml` files define expected behavior.

## Risks
Fixture risks include becoming uncompilable after rustc syntax changes, losing the exact diagnostic trigger after lint logic changes, or accidentally testing a different lint because of small code edits. Path-sensitive tests are also vulnerable to module layout changes.

## Test/Build Signals
Signals come from the Clippy UI test suite. Passing means the fixture still compiles or fails in the expected way and emitted diagnostics match the stored references for this scenario.
