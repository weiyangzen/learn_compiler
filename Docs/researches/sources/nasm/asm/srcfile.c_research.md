# Research: sources/nasm/asm/srcfile.c

## Purpose
Maintains the current source file and line stack used by diagnostics, listings, debug information, and macro expansion context.

## Important APIs/data structures
Defines `_src_top`, `_src_bottom`, `_src_error`, and a static `filename_hash`. Exports `src_init`, `src_free`, `src_set_fname`, `src_set`, `src_macro_push`, and `src_macro_pop`.

## Control flow
`src_set_fname` interns filenames through `hash_find`/`hash_add`, then updates the bottom stack frame. `src_set` combines filename and line updates. `src_macro_push` allocates and links a new bottom stack entry; `src_macro_pop` unlinks and frees it.

## Dependencies
Uses `compiler.h`, `nasmlib.h`, `hashtbl.h`, and `srcfile.h` for memory allocation, filename interning, and stack definitions.

## Integration points
Error reporting and macro expansion code read the global stack through inline helpers in `srcfile.h`. Pointer-stable filename interning enables cheap filename comparisons.

## Risks
Push/pop must be balanced; popping the top sentinel would corrupt global state. Filename strings must be interned through this subsystem before pointer-comparison APIs are used.

## Test/build signals
Tests should cover filename interning, source updates, macro nesting, and diagnostic descent through `_src_error`. Memory leak checks should include `src_free`.
