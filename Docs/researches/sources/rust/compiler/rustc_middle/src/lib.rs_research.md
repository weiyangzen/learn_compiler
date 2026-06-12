# Research: sources/rust/compiler/rustc_middle/src/lib.rs

## Purpose
This is the crate root for `rustc_middle`, the central compiler crate containing shared HIR, THIR, MIR, type-system, query, lint, metadata, and utility definitions used by other rustc crates.

## Important APIs/Data Structures
The file is primarily crate configuration and module publication. It enables numerous internal and nightly features such as `rustc_attrs`, `min_specialization`, `type_alias_impl_trait`, `try_trait_v2`, and `allocator_api`. It declares `tests` under `cfg(test)`, imports local macros with `#[macro_use] mod macros`, publishes the arena macro module, and exposes major modules including `dep_graph`, `hir`, `infer`, `lint`, `metadata`, `middle`, `mir`, `queries`, `query`, `traits`, `ty`, and `util`. `extern crate self as rustc_middle` lets exported macros refer to the crate by absolute path.

## Control Flow
There is no runtime control flow. Build-time control flow is controlled by feature gates, recursion limit, conditional test module inclusion, macro loading order, and public module declarations.

## Dependencies
The crate root depends on sibling source modules being present and on compiler feature support. It is the aggregation point for dependencies pulled by all published modules, including rustc data structures, HIR, MIR, type IR, target, session, and diagnostics crates.

## Integration Points
All listed modules become public API for rustc-internal crates. The macro alias integration is important for `bug!`, `span_bug!`, and arena macros that expand from other crate contexts. The crate-level feature list is also an integration contract with the bootstrap compiler.

## Risks
Feature-gate churn can break the crate before module code is reached. Macro ordering matters: `macros` and `arena` are loaded with `#[macro_use]` so downstream modules can rely on them. Removing `extern crate self as rustc_middle` would break macro expansion paths using `::rustc_middle`.

## Test/Build Signals
The strongest signal is building `rustc_middle` as part of rustc. `cfg(test) mod tests` indicates local unit tests exist elsewhere. Tidy/alphabetical comments around feature flags suggest repository tooling also checks organization of crate attributes.
