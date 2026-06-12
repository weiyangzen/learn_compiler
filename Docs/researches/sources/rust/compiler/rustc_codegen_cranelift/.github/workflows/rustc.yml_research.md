# Research: sources/rust/compiler/rustc_codegen_cranelift/.github/workflows/rustc.yml

## Purpose
This GitHub Actions workflow runs additional rustc-oriented tests for `rustc_codegen_cranelift` on pushes. It checks bootstrap integration and the rustc test suite through repository scripts.

## Important APIs/data structures
The workflow is named `Various rustc tests` and contains two jobs: `bootstrap_rustc` and `rustc_test_suite`. Both run on `ubuntu-latest` with 60-minute timeouts and cache `build/cg_clif` using `rust-toolchain.toml` and `Cargo.lock` in the key.

## Control flow
Both jobs check out the repository, print CPU features, restore/cache the cargo target directory, and run a script. `bootstrap_rustc` runs `./scripts/test_bootstrap.sh`; `rustc_test_suite` installs ripgrep through apt and runs `./scripts/test_rustc_tests.sh`.

## Dependencies
It depends on GitHub Actions checkout/cache actions, Ubuntu hosted runners, apt, ripgrep for the rustc test script, and repository scripts under `scripts/`.

## Integration points
This workflow supplements the main CI by exercising rustc bootstrap and rustc test-suite integration paths that are not covered by ordinary `./y.sh test` runs.

## Risks
Only push events trigger this workflow, so pull requests may not see these checks unless mirrored elsewhere. Scripts are external to this file, so behavior is opaque at the workflow level. Installing ripgrep adds a package-manager dependency to the second job.

## Test/build signals
Passing jobs indicate that cg_clif can participate in the bootstrap-oriented test path and selected rustc tests. Failures point to script logic, toolchain changes, rustc integration regressions, or missing runner dependencies.
