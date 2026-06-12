# Research: sources/rust/compiler/rustc_trait_selection/Cargo.toml

## Purpose
This manifest defines the `rustc_trait_selection` compiler crate, its package metadata, edition, and direct dependencies. The crate hosts trait solving, fulfillment, selection, normalization, region reasoning, opaque-type handling, and diagnostic support for trait and inference errors.

## Important APIs/Data Structures
The manifest itself exposes Cargo package metadata: `name = "rustc_trait_selection"`, `version = "0.0.0"`, and `edition = "2024"`.

Dependency entries are the important data here. They include compiler-internal crates such as `rustc_infer`, `rustc_middle`, `rustc_hir`, `rustc_errors`, `rustc_span`, `rustc_next_trait_solver`, and `rustc_transmute`, plus external crates `itertools`, `smallvec`, `thin-vec`, and `tracing`.

## Control Flow
Cargo consumes this file before compiling the crate. There is no runtime control flow, but dependency resolution determines which crates and features are available to the source files in this package.

## Dependencies
The manifest uses local path dependencies for Rust compiler crates under `../`. `rustc_transmute` is enabled with feature `rustc`. `smallvec` enables `union` and `may_dangle`.

Dependencies are bracketed by tidy comments, indicating that the list is expected to remain alphabetically ordered for repository checks.

## Integration Points
The listed inference diagnostic files rely on `rustc_errors`, `rustc_hir`, `rustc_infer`, `rustc_middle`, `rustc_span`, `itertools`, and `tracing` from this manifest. The crate also integrates with the newer solver through `rustc_next_trait_solver`.

## Risks
Changing dependencies can affect compiler bootstrap layering and tidy checks. Removing or renaming compiler-internal dependencies breaks modules that use those crates directly. Feature changes on external crates may affect layout, MSRV assumptions, or APIs used throughout trait selection.

## Test/Build Signals
Build signals are Cargo/tidy validation: dependency names must resolve, path dependencies must exist, and the tidy-alphabetical block must remain ordered. There are no tests in the manifest itself.
