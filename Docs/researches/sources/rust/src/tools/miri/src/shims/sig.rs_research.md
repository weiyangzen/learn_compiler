# Research: sources/rust/src/tools/miri/src/shims/sig.rs

## Purpose
This module implements signature descriptions and ABI validation for shim calls. It helps each shim reject calls made with incompatible calling conventions, argument counts, or argument/return types.

## Important APIs/Data Structures
`ShimSig<'tcx, ARGS>` stores expected ABI, argument types, and return type. The exported macros `shim_sig!`, `shim_sig_args_sep!`, and `shim_sig_arg!` build these signatures from compact syntax. Public methods include `check_shim_sig_lenient`, `check_shim_sig`, `check_shim_sig_variadic_lenient`, and `check_min_vararg_count`.

## Control Flow
Lenient checking verifies calling convention, non-variadic status, symbol-clash absence, and argument count. Strict checking builds a rustc `FnSig`, computes a full callee ABI, compares it to the caller ABI through `check_shim_abi`, checks for symbol clashes, then returns fixed arguments. Variadic checking validates the fixed count and returns fixed plus variadic slices.

## Dependencies
The module depends on rustc ABI and type APIs, `lookup_exported_symbol` from foreign item dispatch, compiler-builtins detection, and Miri's `check_argument_compat`.

## Integration Points
Most foreign shims call these helpers before reading operands. `check_shim_symbol_clash` prevents a built-in shim from silently overriding a user or dependency symbol, while allowing compiler-builtins symbols to use faster built-ins.

## Risks
Lenient checks do not validate full argument types, so they rely on downstream reads to catch layout issues. Strict checks can be sensitive to rustc ABI changes. Symbol-clash checks can terminate programs that intentionally define names matching shims.

## Test/Build Signals
Tests should cover strict and lenient success, ABI mismatch, unwind mismatch, variadic/non-variadic mismatch, wrong fixed and variadic counts, unsupported macro type syntax, and symbol clashes outside compiler-builtins.
