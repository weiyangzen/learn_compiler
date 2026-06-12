# Research: sources/rust/src/tools/rustfmt/bootstrap.sh

## Purpose
This helper script rebuilds rustfmt in release mode and then reformats selected rustfmt source files and target tests. It is a maintainer convenience for applying the local formatter to its own codebase.

## Important APIs/Data Structures
The script uses shell commands, `cargo build --release`, the freshly built `target/release/rustfmt`, and a loop over `tests/target/*.rs`. It filters test target files by checking whether they contain `rustfmt-` directives.

## Control Flow
Execution builds the release binary, formats `src/lib.rs`, `src/bin/main.rs`, and `src/cargo-fmt/main.rs`, then walks target test files. Files containing rustfmt control directives are skipped; all other target files are formatted with the built binary.

## Dependencies
It depends on Bash, Cargo, grep, a successful release build, and expected rustfmt source/test paths.

## Integration Points
The script integrates the built formatter back into the repository's own source and tests. It complements but does not replace CI because it mutates files and asks maintainers to inspect diffs.

## Risks
It is intentionally broad and can rewrite many target fixtures if the grep filter misses an important directive. It does not set `set -e`, so later commands could run after an earlier failure depending on shell behavior.

## Test/Build Signals
The first signal is a successful `cargo build --release`. The practical validation is inspecting the resulting diff and then running the normal rustfmt test suite.
