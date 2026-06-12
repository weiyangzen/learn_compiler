# Research: sources/rust/compiler/rustc_public/rust-toolchain.toml

## Purpose
This file pins a local toolchain for working with `rustc_public` outside the full rustc bootstrap environment.

## Important APIs/data structures
The file contains a `[toolchain]` table with `channel = "nightly-2023-06-14"` and components `rustfmt` and `rustc-dev`.

## Control flow
Rustup reads this file when commands are run in or below the `rustc_public` directory and selects the pinned nightly with the requested components.

## Dependencies
It depends on rustup toolchain resolution and availability of the specified nightly plus the `rustc-dev` component.

## Integration points
This is a developer-environment integration point for formatting and compiler-internal development. It supports code that uses rustc private crates and unstable features.

## Risks
The pinned nightly can become unavailable in some environments or diverge from the repository's actual compiler sources. A stale pin may produce confusing API mismatches.

## Test/build signals
`rustup show` inside the directory should select the pinned nightly. `cargo check` should be able to find `rustc-dev` artifacts when building outside bootstrap.
