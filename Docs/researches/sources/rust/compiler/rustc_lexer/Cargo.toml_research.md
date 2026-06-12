# Research: sources/rust/compiler/rustc_lexer/Cargo.toml

## Purpose

This manifest defines the standalone `rustc_lexer` crate, a low-level Rust lexer intended to be reusable and not tied to other rustc crates. It declares package metadata, edition, publication-related library behavior, runtime lexer dependencies, and the test dependency used by snapshot-style tests.

## Important APIs/Data Structures

- Package name is `rustc_lexer`, version `0.0.0`, edition `2024`, with `MIT OR Apache-2.0` licensing.
- The blank `[lib]` section is intentionally retained for publishing as `rustc-ap-rustc_lexer`.
- Runtime dependencies are `memchr`, `unicode-properties` with the `emoji` feature and no default features, and `unicode-ident`.
- Dev dependency is `expect-test` for textual token snapshot assertions.

## Control Flow

Cargo consumes this manifest to build the library and tests. The blank library section does not add settings but is part of the publishing contract. The dependency graph keeps the lexer independent from rustc-internal crates while still providing fast byte searching and Unicode identifier/emoji classification.

## Dependencies

`memchr` supports efficient scanning in lexer cursor helpers. `unicode-ident` supplies XID identifier classification and Unicode version data. `unicode-properties` supplies emoji classification and Unicode version data. `expect-test` is used only by `src/tests.rs`.

## Integration Points

The manifest's independence guarantee supports use by `rustc_parse` and by external consumers that need the raw lexer. It also reinforces the source file's `#![deny(unstable_features)]` intent by avoiding rustc-private dependencies.

## Risks

- Removing the blank `[lib]` section would violate the comment's publishing expectation.
- Changing Unicode crate versions independently can trip the compile-time Unicode-version consistency check in `src/lib.rs`.
- Adding rustc-internal dependencies would weaken the crate's reusable/stable-compiler build goal.

## Test/Build Signals

`cargo test -p rustc_lexer` or the equivalent bootstrap test should build the crate and run `expect-test` snapshots. Build failures in `src/lib.rs`'s Unicode-version const check are a direct signal of dependency version mismatch.
