# Research: sources/rust/src/tools/unicode-table-generator/Cargo.toml

Purpose

This manifest defines the `unicode-table-generator` tool crate. The tool generates Rust Unicode property, whitespace, and case-mapping tables for the standard library from Unicode Character Database files.

Important APIs/Data Structures

- Package metadata names the crate `unicode-table-generator`, version `0.1.0`, edition `2024`.
- The only declared dependency is `ucd-parse = "0.1.3"`, which supplies typed parsers for UCD files.

Control Flow

The manifest itself has no runtime control flow. Cargo uses it to compile the generator binary and resolve `ucd-parse` before `src/main.rs` drives downloads, parsing, compression, and output generation.

Dependencies

The manifest depends on crates.io `ucd-parse`. The source code also shells out to `curl` at runtime via `unicode_download.rs`, but that is not represented as a Cargo dependency.

Integration Points

This crate is run through the Rust bootstrap command shown in generated-file comments: `./x run src/tools/unicode-table-generator`. It writes generated files in `library/core` and `library/coretests`.

Risks

The crate tracks Rust edition 2024, so older toolchains cannot build it. The pinned `ucd-parse` version is part of the generator's parsing contract; changing it may affect supported UCD formats or parsed record shapes.

Test/Build Signals

A successful `cargo build` for this manifest confirms dependency resolution and edition support. A full integration signal requires running the generator with output paths and then formatting/testing the generated core Unicode data.
