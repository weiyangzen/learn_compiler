# Research: sources/rust/library/std/src/sys/helpers/mod.rs

## Purpose
Collects small `sys`-internal helpers and re-exports platform-specific helpers for C strings and Windows wide strings.

## Important APIs/Data Structures
Exports `run_path_with_cstr`, `run_with_cstr`, `WStrUnits`, `mul_div_u64`, and `ignore_notfound`. `mul_div_u64` computes a scaled integer product without overflowing by quotient/remainder decomposition.

## Control Flow
The module conditionally compiles helper submodules, re-exports the pieces used by target backends, and provides simple utility functions used directly by filesystem/time/network code.

## Dependencies
Depends on local `small_c_string`, `wstr`, and `crate::io::ErrorKind`. Test coverage is in the sibling `tests` module.

## Integration Points
Linux-oriented code uses the C-string helpers for syscall arguments, Windows code uses `WStrUnits` and `mul_div_u64`, and filesystem cleanup code can use `ignore_notfound` to normalize missing-path races.

## Risks
Risks are mostly cross-target cfg drift and integer overflow assumptions. The comment on `mul_div_u64` states its preconditions, so new callers must only use values where the overall conversion fits in `u64`.

## Test/Build Signals
Signals are the helper unit tests for stack/heap C-string conversion and `mul_div_u64`; build signals are target-specific unused allowances remaining accurate.
