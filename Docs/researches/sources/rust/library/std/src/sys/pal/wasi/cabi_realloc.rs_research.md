# Research: sources/rust/library/std/src/sys/pal/wasi/cabi_realloc.rs

## Purpose
This file provides a weak canonical ABI `cabi_realloc` export for WebAssembly component-model use.

## Important APIs and Data Structures
`FORCE_CODEGEN_OF_CABI_REALLOC` is a `#[used]` static function pointer that forces code generation. `cabi_realloc` is a weak, no-mangle unsafe extern function with C-realloc-like arguments plus alignment.

## Control Flow
If `old_len == 0` and `new_len == 0`, the function returns a non-null aligned dangling pointer. If allocating fresh, it builds a layout for `new_len` and calls `alloc`. If reallocating, it builds a layout for `old_len` and calls `realloc`. Null allocation results call `handle_alloc_error` in debug builds or abort in release builds.

## Dependencies
The file depends on `crate::alloc::{self, Layout}`, pointer helpers, and `super::abort_internal`.

## Integration Points
WASI non-p1 builds include this module so components have a default realloc function that may be overridden by another weak definition.

## Risks
The function uses `Layout::from_size_align_unchecked`; callers must pass valid alignment and size combinations. The weak symbol convention is not itself standardized by the canonical ABI and depends on componentization tooling expectations.

## Test and Build Signals
No direct tests exist. Component-model builds and linker behavior validate that the weak symbol is emitted and overrideable.
