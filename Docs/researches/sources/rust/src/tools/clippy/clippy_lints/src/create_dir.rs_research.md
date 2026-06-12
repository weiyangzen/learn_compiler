# Research: sources/rust/src/tools/clippy/clippy_lints/src/create_dir.rs

## Purpose
This file implements `CREATE_DIR`, a restriction lint suggesting `std::fs::create_dir_all` instead of `std::fs::create_dir`.

## Important APIs/data structures
`CreateDir` is a late lint pass. `check_expr` matches one-argument calls, resolves the callee to the `fs_create_dir` diagnostic item, and uses path segments to build a multipart suggestion.

## Control flow
When a call expression resolves to `std::fs::create_dir`, the diagnostic inserts `_all` after the final path segment. If the call used an imported bare `create_dir`, it also inserts `std::fs::` before the path so the replacement is explicit.

## Dependencies
It depends on rustc HIR call and path forms, diagnostic item resolution, Clippy symbols, and multipart diagnostics.

## Integration points
It is a standalone late expression lint and relies on rustc diagnostic item tagging for the standard-library function.

## Risks
The lint is restriction-level because `create_dir` is sometimes exactly correct. The suggestion may intentionally change behavior by creating parents and ignoring existing intermediate directories differently from the original intent.

## Test/build signals
Tests should cover fully qualified calls, imported bare calls, non-std functions named `create_dir`, wrong arity, and multipart suggestion spans.
