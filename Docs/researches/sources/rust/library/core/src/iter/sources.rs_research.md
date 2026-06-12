# Research: sources/rust/library/core/src/iter/sources.rs

## Purpose
This module is the public facade for core iterator source constructors. It declares the source submodules and re-exports their constructor functions, iterator structs, and the unstable generator macro.

## Important APIs/data structures
- Re-exports stable sources: `empty/Empty`, `from_fn/FromFn`, `once/Once`, `once_with/OnceWith`, `repeat/Repeat`, `repeat_n/RepeatN`, `repeat_with/RepeatWith`, and `successors/Successors`.
- Re-exports unstable sources: `from_coroutine/FromCoroutine` and `generator::iter`.
- Stability attributes on each re-export define the public availability contract seen by `core::iter` and `std::iter` users.

## Control flow
There is no runtime control flow. Compile-time module wiring loads each source file, then exposes selected items from private modules through public `pub use` statements.

## Dependencies
This file depends only on sibling modules under `iter/sources`. Its consumers depend on it through the parent iterator module, which can export all source constructors from one place.

## Integration points
The facade controls names users import from `core::iter`/`std::iter`. It also preserves feature gates and stability metadata, so changing an export here changes public API reachability even if the implementation file remains present.

## Risks
Incorrect stability annotations or missing re-exports can cause public API regressions. Because the implementation modules are private, this file is the access point; removing a `pub use` effectively hides a constructor or type from downstream code.

## Test/build signals
Build signals are mainly API surface checks: compile tests that import each re-export, stability/feature-gate tests for unstable items, and documentation tests from the implementation modules that rely on `std::iter::<name>` paths.
