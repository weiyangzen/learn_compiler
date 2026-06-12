# Research: sources/rust/library/compiler-builtins/crates/symbol-check/tests/input/core_symbols.rs

## Purpose

This no_std fixture intentionally creates an undefined reference to a core library function for symbol-check testing.

## Important APIs/Data Structures

It exports `#[unsafe(no_mangle)] pub fn call_from_core(s: &[u8]) -> &str`, which calls `core::str::from_utf8` and maps errors to an empty string.

## Control Flow

The test compiles this file as a library. The call to `core::str::from_utf8` introduces a mangled core symbol that symbol-check should detect as unresolved unless defined inside the archive.

## Dependencies

Dependencies are `core` and rustc no_std code generation.

## Integration Points

It integrates only with `tests/all.rs::test_core_symbols` as a negative fixture.

## Risks

Compiler optimization or symbol naming changes could alter the exact unresolved symbol, but the regex in symbol-check is designed for old and v0 mangling styles.

## Test/Build Signals

The expected signal is symbol-check failure mentioning one undefined core symbol and `from_utf8`.
