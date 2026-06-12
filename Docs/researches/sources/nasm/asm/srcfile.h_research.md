# Research: sources/nasm/asm/srcfile.h

## Purpose
Defines the source-location tracking interface shared by assembler diagnostics, macro expansion, listing, and debug emission.

## Important APIs/data structures
Defines `struct src_location` and `struct src_location_stack`. Exposes `_src_top`, `_src_bottom`, `_src_error`, plus helpers such as `src_nowhere`, `src_location_same`, `src_get_fname`, `src_set_linnum`, `src_get`, `src_where`, `src_where_top`, `src_where_error`, `src_error_down`, `src_error_reset`, `src_update`, and `src_macro_current`.

## Control flow
Most operations are inline reads or writes against `_src_bottom`. `src_get` updates caller-owned cached filename/line values and returns whether the filename changed, line changed, or nothing changed.

## Dependencies
Includes `compiler.h` for `bool`, integer types, and attributes.

## Integration points
Implemented by `srcfile.c`; consumed by error, preprocessor, macro, listing, and debug-info paths that need current or macro-expanded source positions.

## Risks
Filename equality relies on pointer identity from the intern table. Supplying arbitrary filename pointers to `src_update` or cached comparisons breaks that assumption.

## Test/build signals
Build errors appear broadly because many assembler modules include this header. Tests should validate cached `src_get` return values and macro-stack traversal for nested expansions.
