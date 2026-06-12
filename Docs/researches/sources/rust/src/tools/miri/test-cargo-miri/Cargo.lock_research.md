# Research: sources/rust/src/tools/miri/test-cargo-miri/Cargo.lock

## Purpose
This lockfile pins the dependency graph for a cargo-miri fixture. It keeps cargo-miri or Miri dependency tests reproducible by recording exact package versions and checksums.

## Important APIs/Data Structures
The important data structures are Cargo `[[package]]` records. This file contains 18 parsed package names; early entries include `autocfg`, `byteorder`, `byteorder`, `cargo-miri-test`, `exported_symbol`, `exported_symbol_dep`, `eyre`, `indenter`, `issue_1567`, `issue_1691`, `issue_1705`, `issue_rust_86261`, `once_cell`, `proc-macro2`, `proc_macro_crate`, `subcrate`, `test-local-crate-detection`, `unicode-ident`.

## Control Flow
Cargo reads the lockfile during dependency resolution before compilation. The file has no runtime control flow, but it fixes which crate versions are compiled for host build scripts, proc macros, dev dependencies, and target code.

## Dependencies
Depends on Cargo lockfile format and the package registry/path entries captured in the file. It indirectly affects all fixture crates that rely on the locked dependency graph.

## Integration Points
Integrated by cargo-miri integration test runner as a reproducibility input. It ensures test output changes are caused by cargo-miri or Miri behavior rather than dependency version churn.

## Risks
Regenerating the lockfile can change versions, checksums, or transitive packages and make reference output or build behavior unstable. Removing it would weaken reproducibility for this fixture.

## Test/Build Signals
A successful build with the locked graph is the main signal. Cargo-miri tests that compare stdout/stderr reference files are sensitive to dependency graph changes recorded here.
