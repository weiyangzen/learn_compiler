# Research: sources/rust/compiler/rustc_hir_analysis/Cargo.toml

## Purpose
Defines the `rustc_hir_analysis` compiler crate package, edition, library test settings, and crate dependencies.

## Important APIs/Data Structures
- Package name `rustc_hir_analysis`, version `0.0.0`, edition `2024`.
- Library settings disable unit tests and doctests for this crate target.
- Dependencies include analysis infrastructure crates such as `rustc_hir`, `rustc_middle`, `rustc_infer`, `rustc_trait_selection`, `rustc_errors`, and `rustc_session`, plus external crates `itertools`, `smallvec`, and `tracing`.

## Control Flow
No executable control flow. Cargo uses this manifest to construct the crate graph.

## Dependencies
Most dependencies are path-based compiler crates under `compiler/`. The dependency list is wrapped in tidy alphabetical markers, indicating ordering is enforced by repository tooling.

## Integration Points
This manifest is the build entry for HIR analysis code, including autoderef and well-formedness/type-checking helpers. It connects HIR analysis to type context, inference, trait selection, diagnostics, target data, and lint definitions.

## Risks
Dependency changes can alter build graph layering or violate tidy ordering. Disabling tests/doctests means local unit tests are not expected through this manifest. Edition changes affect parsing and lint behavior for the crate itself.

## Test/Build Signals
Cargo/rustbuild validates manifest syntax, dependency paths, and tidy ordering. Since `test = false` and `doctest = false`, most validation comes from compiler build and UI test suites rather than this crate's own test target.
