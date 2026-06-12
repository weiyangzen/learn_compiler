# Research: sources/rust/library/stdarch/ci/style.sh

## Purpose
This script enforces formatting and shell-script linting for stdarch CI.

## Important APIs/Data Structures
- Rust formatting path: `rustup component add rustfmt-preview`, `cargo fmt --all -- --check`.
- Shell lint path: `shellcheck -e SC2103 ci/*.sh`.
- Clippy commands are present but commented out.

## Control Flow
The script runs with `set -ex`. If rustfmt-preview can be installed, it prints the rustfmt path/version and checks formatting. It then requires `shellcheck --version`; if available, it lints CI shell scripts with one disabled rule, otherwise it exits with failure.

## Dependencies
It depends on POSIX `sh`, rustup, cargo fmt/rustfmt, and shellcheck. It assumes CI shell scripts live under `ci/*.sh`.

## Integration Points
The `style` job in `main.yml` calls this script and most other workflow jobs depend on `style`, making formatting and shell lint a prerequisite for broader CI.

## Risks
Using `rustfmt-preview` may fail if the component naming changes. Shellcheck is mandatory; missing shellcheck fails the job. Clippy is disabled, so style coverage does not include Rust linting beyond formatting.

## Test/Build Signals
Passing this script means workspace formatting is clean and CI shell scripts pass shellcheck with `SC2103` suppressed. It does not compile Rust code beyond whatever cargo fmt needs to inspect.
