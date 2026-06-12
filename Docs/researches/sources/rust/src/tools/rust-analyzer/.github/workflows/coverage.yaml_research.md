# Research: sources/rust/src/tools/rust-analyzer/.github/workflows/coverage.yaml

## Purpose
This workflow generates and uploads rust-analyzer workspace coverage.

## Important APIs/Data Structures
It defines one `coverage` job with `RUSTC_BOOTSTRAP=1`, installs stable Rust components, cargo-llvm-cov, and nextest, then outputs `lcov.info`.

## Control Flow
On pull requests and pushes, the job checks out code, installs stable Rust with `rust-src`, `rustc-dev`, `rustfmt`, and llvm tools, runs `cargo llvm-cov --workspace --lcov --output-path lcov.info`, then uploads to Codecov.

## Dependencies
It depends on cargo-llvm-cov, nextest, Codecov's GitHub Action, `CODECOV_TOKEN`, and `.codecov.yml`.

## Integration Points
Coverage results feed Codecov status/reporting for rust-analyzer.

## Risks
`fail_ci_if_error: false` means Codecov upload issues do not fail CI. Coverage generation can be expensive because it covers the whole workspace.

## Test/Build Signals
The main signals are successful `cargo llvm-cov` output and a Codecov upload log for `lcov.info`.
