# Research: sources/rust/library/core/src/primitive_docs.rs

## Purpose

This file provides rustdoc source for Rust primitive types. It does not implement primitive behavior; instead, it binds documentation modules to compiler-known primitive names with `#[rustc_doc_primitive]` and records semantics, invariants, examples, ABI notes, trait implementation summaries, and safety guidance.

## Important APIs and Data Structures

- Documented primitives include `bool`, `!`, `char`, `()`, raw pointers, arrays, slices, `str`, tuples, `f16`, `f32`, `f64`, `f128`, integer types, pointer-sized integer types, references, and function pointers.
- Each primitive has a `mod prim_* {}` item carrying rustdoc attributes and stability metadata.
- Hidden impls for `!`, `()`, single-element tuples, and `fn(T) -> Ret` exist to make inherent/auto-trait documentation render correctly.
- The floating-point sections document IEEE formats, NaN bit-pattern behavior, target-specific NaN payloads, and algebraic operators.
- Pointer, reference, and function-pointer sections document safety invariants, ABI compatibility, provenance-sensitive casts, nullability, and trait implementations.

## Control Flow

There is no runtime control flow. The file is consumed by rustdoc and compiler documentation passes. The order is the documentation order for primitive pages. Hidden impl blocks are not behavioral implementations in the usual sense here; they are hooks to make documentation collection render expected primitive information.

## Dependencies

The file depends on rustdoc-specific `#[rustc_doc_primitive]`, stability attributes, and many intra-doc links into `core`, `std`, the Reference, the Book, Nomicon, and external Unicode/IEEE background references. Examples mention APIs from `ptr`, `slice`, `str`, `mem`, `alloc`/`std` types such as `Box`, `Vec`, `String`, `Rc`, and traits such as `TryFrom`, `IntoIterator`, `Hash`, `Ord`, and formatting traits.

## Integration Points

Rustdoc uses this file to generate primitive documentation pages. The compiler and library documentation pipeline rely on the primitive names matching language primitives exactly. The documented contracts feed unsafe-code guidance, FFI expectations, edition notes for array iteration, and language-feature documentation for unstable types such as `!`, `f16`, and `f128`.

## Risks

Documentation here functions as part of Rust's public contract. Incorrect safety text for references, raw pointers, UTF-8 `str`, function-pointer ABI compatibility, or floating-point NaN behavior can mislead unsafe-code authors. Intra-doc links are numerous and easy to break. Stability attributes must align with language/library stabilization. Target-specific floating-point and ABI notes are especially sensitive because they affect portability expectations.

## Test and Build Signals

Signals include rustdoc build success, link validation, doctest pass/fail expectations, compile-fail example validation, stability linting, and documentation tests for primitive pages. Compiler/rustdoc tests around primitive docs, hidden impl rendering, and trait implementation collection are the most relevant build signals.
