# Research: sources/rust/src/tools/rustfmt/ci/integration.sh

## Purpose
This CI integration script installs the current rustfmt and runs formatting/build checks against selected upstream Rust ecosystem repositories.

## Important APIs/Data Structures
It requires the `INTEGRATION` environment variable. Helper functions include `check_fmt_with_all_tests`, `check_fmt_with_lib_tests`, `check_fmt_base`, and `show_head`. The case statement maps repository names to GitHub organizations and test modes.

## Control Flow
The script installs rustfmt with nightly channel variables, prints `cargo fmt -- --version`, clones the selected repository, records its HEAD, runs `cargo test` to detect already-broken projects, formats with `cargo fmt --all -v`, rejects internal errors or warnings in output, checks formatting idempotence via `cargo fmt --all -- --check`, then reruns cargo tests.

## Dependencies
It depends on Bash, git, cargo, network access, upstream repository health, and `cargo fmt` resolving to the installed local rustfmt/cargo-fmt pair.

## Integration Points
This is a high-level compatibility gate for the `cargo-fmt` frontend and rustfmt formatter behavior across real projects.

## Risks
The script can be flaky because it clones live upstream repositories. It also notes stale `cargo-fmt` risk from cached installs. Output grep checks may miss changed warning formats or reject benign text.

## Test/Build Signals
Successful completion for each `INTEGRATION` value shows rustfmt can format the target repository, pass its own check mode, and preserve that repository's tests.
