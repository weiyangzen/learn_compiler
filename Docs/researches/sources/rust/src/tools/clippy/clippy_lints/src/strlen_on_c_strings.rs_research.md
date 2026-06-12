# Research: sources/rust/src/tools/clippy/clippy_lints/src/strlen_on_c_strings.rs

## Purpose

Implements the complexity `STRLEN_ON_C_STRINGS` lint, replacing unsafe `libc::strlen(cstr.as_ptr())` on `CString`/`CStr` values with safe length APIs.

## Important APIs/Data Structures

`StrlenOnCStrings` stores MSRV. The pass matches a `libc::strlen` call, an `as_ptr` receiver, and a receiver type that peels to the `CStr` lang item. It classifies whether the original expression is a `CString`, `CStr`, or a deref-to-`CStr` type.

## Control Flow

`check_expr` skips expansions, detects `strlen(self_arg.as_ptr())`, then chooses the lint span. If the call is the only unsafe operation in a user-provided unsafe block, it can replace the whole unsafe block; otherwise it replaces the call. It suggests `count_bytes()` when MSRV allows it, or `to_bytes().len()` otherwise.

## Dependencies

Depends on libc symbol matching, HIR call/method matching, type adjustment and lang items, unsafe-expression analysis, MSRV constants, and source snippets.

## Integration Points

Integrates with Clippy's libc symbol support and Rust FFI string types. It is MSRV-sensitive because `CStr::count_bytes` is newer than `to_bytes().len()`.

## Risks

The lint only catches direct `strlen(value.as_ptr())` patterns. Replacing an entire unsafe block is only safe when `self_arg` is not unsafe; the explicit `is_expr_unsafe` check is therefore critical.

## Test/Build Signals

Tests should cover `CString`, `&CStr`, custom deref-to-`CStr`, unsafe-block replacement, fallback MSRV, macro suppression, non-libc `strlen`, and cases where other unsafe operations keep the span on the call.
