# Research: sources/rust-clippy/clippy_lints/src/create_dir.rs

## Purpose
This file implements `CREATE_DIR`, a restriction lint that suggests `std::fs::create_dir_all` when code calls `std::fs::create_dir`.

## Important APIs and Data Structures
- `CreateDir` is a stateless late lint pass.
- `check_expr` recognizes one-argument function calls.
- The diagnostic item `sym::fs_create_dir` identifies the standard `create_dir` function.

## Control Flow
The pass matches call expressions, resolves the callee path, and verifies that the resolved definition is `std::fs::create_dir`. It emits a multipart suggestion that appends `_all` to the final path segment. If the call was imported as a single-segment name, it also prefixes `std::fs::` so the suggestion clearly targets `create_dir_all`.

## Dependencies
The file uses `clippy_utils::diagnostics::span_lint_and_then`, rustc HIR expressions and paths, late lint APIs, and the `fs_create_dir` diagnostic symbol.

## Integration Points
This is a standalone late lint pass registered with `declare_lint_pass!`. It depends on rustc name resolution so aliases or imports that resolve to `std::fs::create_dir` are handled.

## Risks
The lint is restriction-level because `create_dir` can be the correct API when exactly one directory should be created and existing paths should error. The suggestion is `MaybeIncorrect` for that reason. Path rewriting for imported names may change style or require imports to be adjusted.

## Test and Build Signals
Tests should cover fully qualified calls, imported `create_dir`, non-std functions named `create_dir`, calls with different arity, and suggestion spans. Build signals include diagnostic item changes for filesystem functions and HIR path shape changes.
