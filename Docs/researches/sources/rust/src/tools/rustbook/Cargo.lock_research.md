# Research: sources/rust/src/tools/rustbook/Cargo.lock

## Purpose

Pins the dependency graph for the `rustbook` tool workspace so mdBook-related builds are reproducible.

## Important APIs and Data Structures

The lockfile uses Cargo lock format version 4. It includes registry packages such as `clap`, `mdbook-driver`, `mdbook-i18n-helpers`, and `tracing-subscriber`, plus local/root packages including `rustbook`, `mdbook-spec`, and `mdbook-trpl`.

## Control Flow

Cargo reads the lockfile during locked builds, matching package names, versions, sources, checksums, and dependency edges before compiling `rustbook` and its workspace member.

## Dependencies

Depends on Cargo's lockfile parser, crates.io index checksums, and path dependencies declared by `Cargo.toml`.

## Integration Points

Integrated with `sources/rust/src/tools/rustbook/Cargo.toml` and any build/test invocation that uses `--locked` or relies on stable mdBook dependency versions.

## Risks

Risks include lockfile drift after manifest changes, stale checksums when dependencies are upgraded incorrectly, and incompatibility if Cargo lockfile format expectations change.

## Test and Build Signals

Signals are `cargo check --locked` and `cargo metadata --locked` for the rustbook manifest. Regeneration should accompany intentional manifest dependency changes.
