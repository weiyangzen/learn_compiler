# Research: sources/rust/library/compiler-builtins/crates/symbol-check/tests/all.rs

## Purpose

This integration test suite exercises the symbol-check binary against generated Rust and C/assembly fixtures across host or configured target triples.

## Important APIs/Data Structures

`AssertExt` adds stderr substring checks. `TestTarget` abstracts `SYMCHECK_TEST_TARGET`, rustc builds, cc builds, object format detection, executable support, no-OS detection, and output flags.

## Control Flow

Tests compile fixtures into libraries, objects, or executables, then invoke `symbol-check --check`. They assert failures for duplicate symbols, unresolved core symbols, default-visible globals, missing or executable GNU stack metadata, and executable `PT_GNU_STACK`; good library and binary fixtures must pass with visibility disabled where appropriate.

## Dependencies

Dependencies are `assert_cmd`, `cc`, `tempfile`, `object::BinaryFormat`, rustc, a C compiler, and the files in `tests/input`.

## Integration Points

The suite validates the binary as a black-box host program while allowing target-specific skips for Windows, non-ELF, no-OS, and ppc64be behavior.

## Risks

Some checks are environment-sensitive, especially nested-function C support, executable support, and assembly compilation. Local runs may exercise fewer paths than CI with `SYMCHECK_TEST_TARGET` set.

## Test/Build Signals

Signals are passing `cargo test -p symbol-check`; stderr substring assertions confirm diagnostics remain user-visible and specific.
