# Research: sources/rust/library/stdarch/crates/stdarch-gen-hexagon/Cargo.toml

## Purpose

This manifest defines the `stdarch-gen-hexagon` Rust crate. Within the `stdarch` crate family, it identifies a Hexagon generator package and declares the minimum package metadata and third-party dependency needed to build it.

The file is not executable logic itself; it is the Cargo contract that lets Cargo discover the crate, compile it with the correct Rust edition, apply the Rust project's licensing metadata, and resolve generator dependencies.

## Important APIs and Data Structures

The important structures are Cargo manifest tables:

- `[package]` names the crate `stdarch-gen-hexagon`, sets its version to `0.1.0`, records the Rust project authorship, declares dual `MIT OR Apache-2.0` licensing, and selects edition `2021`.
- `[dependencies]` declares `regex = "1.10"`, making the regular-expression API available to this generator crate.

There are no Rust APIs, functions, or in-file data structures in this source file. Its public interface is the package metadata consumed by Cargo and repository tooling.

## Control Flow

Cargo reads this file before building or running the `stdarch-gen-hexagon` crate. The manifest controls dependency resolution first, then compilation settings such as the 2021 edition, then package identity for commands like `cargo build`, `cargo run`, `cargo metadata`, and workspace-level operations.

The only dependency edge expressed here is from `stdarch-gen-hexagon` to `regex`. Any source code under the crate can then import `regex` according to Cargo's normal dependency wiring.

## Dependencies

The sole external crate dependency is `regex` version `1.10`, using Cargo's compatible-version semantics. That permits patch and compatible minor updates in the `1.x` line beginning at `1.10.0`, subject to the repository lockfile and workspace dependency resolution.

The manifest also depends on the ambient Cargo/Rust toolchain understanding edition `2021`. License and author fields are metadata dependencies for policy, publication, and auditing rather than compilation.

## Integration Points

This file integrates with Cargo as the build entry for the `stdarch-gen-hexagon` crate. It is likely referenced by workspace commands from the surrounding Rust repository and by developers running generator-specific `cargo` commands inside `sources/rust/library/stdarch/crates/stdarch-gen-hexagon`.

It also sits beside the related `stdarch-gen-hexagon-scalar` generator crate. The shared `regex` dependency indicates that Hexagon generator tooling in this area is expected to parse structured source or header text using regular expressions, though this manifest alone does not define the parsing behavior.

## Risks

The manifest is minimal, so most behavioral risk lives in the crate's Rust sources rather than here. The main manifest-level risk is dependency drift: `regex = "1.10"` allows newer compatible `regex` releases, which is normally desirable but can affect reproducibility if the lockfile is regenerated or absent.

Another risk is metadata skew with sibling generator crates. If this crate requires additional dependencies or edition-specific language features in its source, this manifest must stay synchronized or builds will fail. Conversely, unused dependencies can hide stale generator design assumptions.

Because no binary or library target is explicitly declared, Cargo relies on conventional target discovery. That is correct only if the crate keeps standard paths such as `src/main.rs` or `src/lib.rs`.

## Test and Build Signals

The basic build signal is `cargo check` or `cargo build` in `sources/rust/library/stdarch/crates/stdarch-gen-hexagon`, which verifies that edition selection and dependency resolution are sufficient for the crate sources.

`cargo metadata` should show package name `stdarch-gen-hexagon`, edition `2021`, and a dependency edge to `regex`. If generator code imports `regex`, successful compilation confirms that this manifest exposes the required crate.

There are no tests declared in this manifest. Any test signal would come from conventional Cargo test discovery in the crate's source tree or from workspace-level tests that execute or validate generated Hexagon stdarch output.
