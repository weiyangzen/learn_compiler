# Research: sources/rust/compiler/rustc_codegen_cranelift/scripts/test_rustc_tests.sh

## Purpose

`test_rustc_tests.sh` runs a curated subset of rustc's own testsuite under cg_clif after removing tests that require unsupported features or incompatible harness assumptions.

## Important APIs/Data Structures

Important behavior includes sourcing `setup_rust_fork.sh`, ensuring `rg`, deleting should-fail/build-fail/run-fail and unsupported tests, restoring special auxiliary files, copying `rustdoc-clif` to `rustdoc`, patching compiletest, and invoking `./x.py test` over codegen-units, run-make, run-make-cargo, ui, and incremental tests.

## Control Flow

The script prepares the rust fork, mutates the test tree by removing many categories of tests, applies a compiletest patch to avoid forcing `RUSTC_BOOTSTRAP=-1`, and runs the remaining tests with verbose run-make subprocess output disabled.

## Dependencies

Dependencies include bash, ripgrep, git, Rust bootstrap, `setup_rust_fork.sh`, the cg_clif dist, and detailed knowledge of rustc test paths and directives.

## Integration Points

It integrates cg_clif with upstream rustc regression coverage and documents current unsupported feature areas by the removal list.

## Risks

Risks include very brittle path-based removals, masking real regressions by over-filtering, upstream test renames, destructive mutation of the rust checkout, and long runtime.

## Test/Build Signals

Signals are successful `x.py test` completion for the curated directories and failures indicating either cg_clif regressions or stale filtering against upstream tests.
