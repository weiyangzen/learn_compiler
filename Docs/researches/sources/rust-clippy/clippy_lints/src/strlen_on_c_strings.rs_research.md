# Research: sources/rust-clippy/clippy_lints/src/strlen_on_c_strings.rs

## Purpose
Implements the `STRLEN_ON_C_STRINGS` complexity lint. It warns when `libc::strlen` is called on a `CString`/`CStr` pointer obtained through `.as_ptr()`, suggesting safe Rust length APIs instead.

## Important APIs/Data Structures
`StrlenOnCStrings` stores `Msrv`. The pass recognizes `libc::strlen`, `.as_ptr()`, and adjusted receiver types that peel to the `CStr` lang item or `CString` diagnostic item.

## Control Flow
`check_expr` matches `strlen(recv.as_ptr())` outside expansions. If the receiver dereferences to `CStr`, it classifies the user-facing type name. It widens the lint span to a containing user-provided unsafe block when that block only exists for the `strlen` call and the receiver expression is otherwise safe. The suggestion is `.count_bytes()` when MSRV supports it, otherwise `.to_bytes().len()`.

## Dependencies
The lint depends on libc symbol matching, C string diagnostic/lang items, MSRV `CSTR_COUNT_BYTES`, unsafe-expression detection, HIR parent-node lookup, and source snippets.

## Integration Points
It integrates with Clippy config for MSRV and with unsafe-block handling to remove unnecessary `unsafe { ... }` wrappers in the emitted suggestion when possible.

## Risks
The lint only detects direct `strlen(x.as_ptr())` shapes. It cannot reason about pointer variables previously derived from C strings. Suggestion applicability depends on whether the unsafe span and receiver snippet are source-stable.

## Test/Build Signals
No inline tests are present. UI tests should cover `CString`, `CStr`, deref-to-`CStr` types, unsafe block span replacement, unsafe receiver expressions, MSRV alternatives, macro exclusions, and non-`strlen` calls.
