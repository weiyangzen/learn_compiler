# Research: sources/rust-bindgen/rustfmt.toml

## Purpose
This file defines rustfmt style settings for rust-bindgen.

## Important APIs/data structures
It sets `max_width = 80` and `binop_separator = "back"`.

## Control flow
There is no control flow. rustfmt reads this TOML when formatting Rust source files in the repository.

## Dependencies
It depends on rustfmt supporting the configured keys.

## Integration points
Developer formatting commands and CI formatting checks use these style choices.

## Risks
Changing formatting settings creates broad source churn. Unsupported options on older rustfmt versions can produce warnings or failures.

## Test/build signals
The main signal is a passing formatting check using the repository's expected rustfmt version.
