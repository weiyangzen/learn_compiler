# Research: sources/rustup/triagebot.toml

## Purpose
This file configures Rust's triagebot behavior for the rustup repository, mainly issue relabeling, assignment, and transfer support.

## Important APIs/data structures
The important TOML sections are `[relabel]`, `[assign]`, and `[transfer]`. `allow-unauthenticated` lists labels that unauthenticated users may apply, including common labels such as `bug`, `enhancement`, `question`, `security`, `website`, and wildcard families `O-*` and `A-*`.

## Control flow
There is no executable control flow. Triagebot reads the TOML and applies permissions and feature toggles when processing GitHub comments or actions.

## Dependencies
It depends on the triagebot service schema and the Rust project infrastructure that hosts triagebot.

## Integration points
The config integrates repository issue workflows with Rust organization automation, including label management and issue transfers.

## Risks
Overly broad label patterns can allow unintended unauthenticated relabeling. Empty sections like `[assign]` still enable/default behavior only as interpreted by triagebot, so schema changes could alter behavior.

## Test/build signals
There is no local build signal. Validation comes from triagebot accepting the configuration and repository automation behaving as expected.
