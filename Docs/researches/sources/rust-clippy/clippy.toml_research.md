# Research: sources/rust-clippy/clippy.toml

## Purpose
This is Clippy's own lint configuration for the Clippy repository.

## Important APIs/data structures
It disables exported-API breakage avoidance, enables inconsistent struct initializer checking and commented-code linting, and configures three `disallowed-methods` entries for rustc lint emission APIs with replacement guidance.

## Control flow
Clippy reads this TOML through `clippy_config` before linting the repository. The disallowed methods are resolved to definitions and used by the corresponding lint.

## Dependencies
It depends on Clippy's config schema and the configured rustc paths remaining valid.

## Integration points
This file feeds directly into repository lint runs and reinforces use of `clippy_utils::diagnostics::span_lint*` helpers.

## Risks
If rustc paths move, config loading can warn unless entries are adjusted or marked invalid. The settings make Clippy's own CI stricter than defaults.

## Test/build signals
Signals are successful `cargo clippy` or CI lint runs without violations of the configured disallowed methods.
