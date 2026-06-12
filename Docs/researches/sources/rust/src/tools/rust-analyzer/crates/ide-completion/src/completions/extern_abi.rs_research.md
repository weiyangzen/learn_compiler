# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/extern_abi.rs

## Purpose
This module completes ABI string contents in `extern "..."` function or block syntax.

## Important APIs/data structures
- `SUPPORTED_CALLING_CONVENTIONS` lists ABI strings.
- `complete_extern_abi` is the entry point.

## Control flow
The function checks that the expanded string's parent is an `ast::Abi`. If so, it uses the quote-inner range and emits each supported calling convention as a keyword completion.

## Dependencies
It depends on syntax string helpers, AST parent casting to `ast::Abi`, and completion item construction.

## Integration points
String literal completion can call this for ABI strings. It is independent of expression/path completion and complements environment variable and format-string completion.

## Risks
The ABI list is static and comments note many entries are feature-gated; the function currently does not filter by enabled features. Because it uses the expanded string parent, macro or parse-edge contexts must preserve ABI parentage to work.

## Test/build signals
Inline tests verify no completion outside strings, no completion without an extern ABI parent, and successful edit insertion for `extern "$0" fn foo {}`.
