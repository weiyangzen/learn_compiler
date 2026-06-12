# Research: sources/rust/compiler/rustc_mir_build/src/lib.rs

## Purpose

This file is the crate root for `rustc_mir_build`, the rustc component that constructs MIR from HIR/THIR and exposes MIR-build-adjacent compiler queries. It enables crate features needed by the implementation, declares the crate's internal modules, and provides the `provide` function that wires this crate into rustc's query and hook provider table.

## Important APIs/Data Structures

- `pub fn provide(providers: &mut Providers)`: the only public API in this file. It installs query implementations and hooks into `rustc_middle::util::Providers`.
- Internal modules declared here:
  - `builder`: MIR construction implementation and build hook.
  - `check_tail_calls`: explicit tail-call validation query.
  - `check_unsafety`: unsafe operation checking query.
  - `errors`: diagnostic structs shared by MIR build, unsafe checking, and THIR pattern logic.
  - `pub mod thir`: THIR lowering and pattern/constant query support.
- Feature gates used by this crate: `deref_patterns` and `try_blocks`.

## Control Flow

`provide` performs direct assignment into the provider table. It maps match checking, literal-to-const conversion, closure capture name reporting, unsafety checking, tail-call checking, THIR-body construction, and MIR inner build to the corresponding module functions. There is no runtime branching here; rustc later invokes these functions through its query system.

## Dependencies

- `rustc_middle::util::Providers` is the integration point for registering query implementations and hooks.
- Local module functions referenced:
  - `thir::pattern::check_match`
  - `thir::constant::lit_to_const`
  - `builder::closure_saved_names_of_captured_variables`
  - `check_unsafety::check_unsafety`
  - `check_tail_calls::check_tail_calls`
  - `thir::cx::thir_body`
  - `builder::build_mir_inner_impl`

## Integration Points

This file is the top-level integration adapter between the `rustc_mir_build` crate and the compiler driver/query engine. Any query listed in `provide` becomes part of rustc's provider set for MIR/THIR construction and validation. Downstream compiler phases depend on these providers to produce THIR, validate unsafe operations and explicit tail calls, and build MIR bodies.

## Risks

- Provider assignments are central wiring: assigning a query to the wrong function can miscompile, skip diagnostics, or create query-cycle failures.
- The module list controls crate visibility. Making modules public or private incorrectly affects internal boundaries and external crate API surface.
- Feature-gate declarations are crate-wide; removing or changing them can break syntax or library features used elsewhere in the crate.

## Test/Build Signals

- Build signal: this file must compile with all referenced modules and function signatures matching the `Providers` table fields.
- Query integration signal: rustc tests that require THIR construction, match checking, MIR building, unsafe checking, explicit tail calls, or literal constants exercise this provider wiring indirectly.
- A failure here is likely to appear as crate compile errors, missing provider panics, query signature mismatches, or broad compiler test failures rather than a narrow unit-test failure.
