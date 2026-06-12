# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_c_str_literals.rs

## Purpose
Detects manual construction of C string pointers or `CStr` values from nul-terminated string or byte-string literals and suggests Rust `c"..."` literals when available.

## Important APIs/Data Structures
Entry points are `check_as_ptr` for literal `.as_ptr()` patterns and `check` for `CStr` constructor calls. Helpers include `is_c_str_function`, `check_from_ptr`, `check_from_bytes`, `rewrite_as_cstr`, `peel_ptr_cast`, and `peel_ptr_cast_ancestors`.

## Control Flow
The lint requires Edition 2021 and the `C_STR_LITERALS` MSRV. `check_as_ptr` handles cooked string/byte literals and avoids duplicating diagnostics when the parent call is a relevant `CStr` function. `check` recognizes `CStr::from_bytes_with_nul`, `from_bytes_with_nul_unchecked`, and `from_ptr`, then rewrites trailing nul literals to `c` literals. It removes `.unwrap()`/`.expect()` spans when appropriate.

## Dependencies
Uses Clippy diagnostics, MSRV, snippets, parent-expression lookup, HIR paths, lang item `CStr`, AST literal styles, spans, and symbols.

## Integration Points
Called for method and call expressions in the methods lint pass. Emits `MANUAL_C_STR_LITERALS`.

## Risks
Only cooked literals are accepted. `rewrite_as_cstr` must correctly identify nul suffix encodings, and raw/cast contexts may require non-machine applicability because pointer types can differ.

## Test/Build Signals
Tests should cover `b"...\0"`, `"\0"`, `\x00`, literal nul bytes, `.cast()`, `as *const _`, `from_ptr`, checked/unchecked constructors, unwrap/expect, editions, and MSRV.
