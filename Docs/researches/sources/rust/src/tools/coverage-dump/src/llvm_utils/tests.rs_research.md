# Research: sources/rust/src/tools/coverage-dump/src/llvm_utils/tests.rs

## Purpose

Tests LLVM string literal unescaping behavior for empty, plain, backslash, hex, and mixed escape inputs.

## Important APIs/Data Structures

Each test calls `unescape_llvm_string_contents` with a raw LLVM string-literal content fragment and compares the produced byte vector to expected bytes.

## Control Flow

The tests are independent pure-function checks. They validate that `\\` becomes one backslash and that hex escapes are case-insensitive.

## Dependencies

Depends only on the parent module's `unescape_llvm_string_contents`.

## Integration Points

Protects all higher-level coverage/profile parsers that consume escaped LLVM IR byte arrays.

## Risks

Does not test malformed escape sequences or non-hex alphanumeric escapes, which currently would panic in the helper.

## Test/Build Signals

`cargo test` should execute these quickly. Failures indicate regressions in escape regex matching or replacement semantics.
