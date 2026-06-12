# Research: sources/rust-clippy/rustfmt.toml

## Purpose
TOML configuration file in the Clippy subset. Rustfmt policy file for the Clippy checkout.

## Important APIs/Data Structures
Important structures/keys: max_width, comment_width, match_block_trailing_comma, wrap_comments, edition, error_on_line_overflow, imports_granularity, style_edition, ignore.

## Control Flow
Control flow is declarative: the relevant tool reads this TOML and applies its keys during formatting, toolchain selection, lint configuration, package loading, or test execution.

## Dependencies
Depends on the consumer matching the TOML schema and on repository-relative file discovery.

## Integration Points
Integrated by rustup, rustfmt, Clippy config loading, Cargo, or the local test harness according to the file path.

## Risks
Risks include schema drift, malformed values, and changes in default behavior that alter how this configuration is interpreted.

## Test/Build Signals
Signals are tool startup/parse success and downstream formatting, build, or UI-test results.
