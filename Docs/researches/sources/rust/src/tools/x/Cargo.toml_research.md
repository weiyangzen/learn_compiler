# Research: sources/rust/src/tools/x/Cargo.toml

Purpose

This manifest defines the `x` helper tool, a convenience wrapper for running Rust's `x.py` bootstrap command from any subdirectory of a compiler checkout.

Important APIs/Data Structures

- Package name is `x`, version `0.1.1`, description `Run x.py slightly more conveniently`, edition `2024`.
- `publish = false` marks it as an internal tool.
- No dependencies are declared.

Control Flow

Cargo compiles `src/main.rs` as a standard binary crate using only the Rust standard library. Runtime behavior is implemented in the source file.

Dependencies

The manifest has no external crate dependencies, but edition 2024 requires a sufficiently recent compiler.

Integration Points

The binary integrates with Rust bootstrap workflows by discovering checkout roots and delegating to `x`, `x.ps1`, or `x.py`.

Risks

The tool is tied to Rust checkout conventions. Because it is unpublished and dependency-free, behavior changes are entirely local to `src/main.rs`.

Test/Build Signals

A successful Cargo build confirms edition support and standard-library-only compilation. Functional signals come from running the binary inside and outside Rust checkout directories.
