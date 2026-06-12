# Research: sources/rust/tests/ui/scalable-vectors/bad-architectures.rs
## Purpose
This listed file exercises scalable SIMD vector type checking and codegen restrictions for `bad-architectures`. Source comments summarize the scenario as: Confirm that non-AArch64 and non-RISC-V targets error when compiling scalable vectors (see #153593). In compiletest terms, it anchors one or more compiler diagnostics.

## Important APIs/Data Structures
- struct `ScalableVec`
- Attributes present: `#![crate_type = "lib"]`, `#![feature(rustc_attrs)]`, `#[rustc_scalable_vector(4)]`.

## Control Flow
- The file is mostly declarative: rustc parses the listed items, resolves names/types, and compares diagnostics against annotations.

## Dependencies
- No explicit imports or extern crates are visible; dependencies are primarily the language prelude, compiletest harness, and rustc diagnostics.

## Integration Points
- Target filters and needs directives constrain where the harness should run this test.

## Risks
- Scalable vector validation is tied to target architecture support and LLVM scalable-vector restrictions.
- Inline `//~` expectations make wording/span changes visible even when the semantic behavior is unchanged.

## Test/Build Signals
- Compiletest directives observed: `ignore-aarch64`, `ignore-riscv32`, `ignore-riscv64`.
- Inline diagnostic expectation markers: 1.
- Crate/item attributes influencing the build: `#![crate_type = "lib"]`, `#![feature(rustc_attrs)]`, `#[rustc_scalable_vector(4)]`.
- Platform/configuration tokens seen in source: `aarch64`.
- Source size: 13 line(s), 335 byte(s), from the listed file only.
