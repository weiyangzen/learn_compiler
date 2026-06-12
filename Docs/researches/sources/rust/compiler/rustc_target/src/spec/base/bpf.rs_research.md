# Research: sources/rust/compiler/rustc_target/src/spec/base/bpf.rs

## Purpose
Defines common options for BPF targets, parameterized by endianness.

## Important APIs/Data Structures
Exposes `opts(endian: Endian) -> TargetOptions`. Important fields include BPF linker flavor, assembly allowed, disabled CAS, dynamic linking, no builtins, abort panics, PIE, disabled function merging, bitcode objects, single-thread mode, and 64-bit atomics.

## Control Flow
`opts` returns a `TargetOptions` literal using the supplied endian value.

## Dependencies
Uses `rustc_abi::Endian` and spec enums for linker flavor, merge functions, and panic strategy.

## Integration Points
Concrete big- and little-endian BPF targets call this function to share all non-endian behavior.

## Risks
BPF kernel and userspace loader limitations drive function merging and atomic defaults. Changing them can produce programs older kernels or loaders cannot relocate/load.

## Test/Build Signals
BPF target compile tests, bitcode object validation, loader smoke tests, and atomics/codegen checks for v2/v3 CPU assumptions are relevant.
