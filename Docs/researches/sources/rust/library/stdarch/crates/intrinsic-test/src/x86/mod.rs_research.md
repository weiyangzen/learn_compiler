# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/x86/mod.rs

## Purpose

`x86/mod.rs` wires x86 XML parsing and configuration into the common intrinsic-test generation framework.

## Important APIs/Data Structures

The main type is `X86ArchitectureTest { intrinsics: Vec<Intrinsic<X86IntrinsicType>> }`, implementing `SupportedArchitectureTest` with x86 headers, generated Rust definitions, cfgs, and a broad list of compiler `-m` feature flags.

## Control Flow

`create` parses XML intrinsics, sorts and deduplicates by name, computes sample size, filters out void, bfloat, no-argument, pointer, 128-bit element, and skipped intrinsics, then stores the sampled list.

## Dependencies

Dependencies are local x86 parser/type/config/constraint modules, common CLI and generator traits, and `TypeKind`.

## Integration Points

It integrates with `main.rs` for x86 target selection and with common generation methods that emit C wrappers and Rust comparison crates.

## Risks

Risks include hard-coded feature flags not matching the host compiler, filtering away useful coverage, sample truncation, and deduplicating overloads by name only.

## Test/Build Signals

Build/test signals are generated x86 C wrappers compiling with `immintrin.h` and the listed `-m` flags, plus Rust crates linking wrapper libraries and running comparisons.
