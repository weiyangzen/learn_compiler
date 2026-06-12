# Research: sources/llvm-project/polly/lib/External/isl/isl_id_to_pw_aff.c

## Purpose

`isl_id_to_pw_aff.c` instantiates isl's generic hash-map template for maps from `isl_id` keys to `isl_pw_aff` values.

## Important APIs and Data Structures

- Defines `ISL_KEY isl_id`, `ISL_VAL isl_pw_aff`, `ISL_HMAP_SUFFIX id_to_pw_aff`, and `ISL_HMAP isl_id_to_pw_aff`.
- Key equality is pointer equality on interned ids.
- Value equality uses `isl_pw_aff_plain_is_equal()`.
- Printing uses `isl_printer_print_id()` and `isl_printer_print_pw_aff()`.
- Reading uses `isl_stream_read_id()` and `isl_stream_read_pw_aff()` with read-from-string enabled.

## Control Flow

The hand-written file configures the key/value contract and includes `<isl/hmap_templ.c>`. Generated code implements map allocation, mutation, lookup, equality, print/read, copy/free, and traversal.

## Dependencies

The file includes `isl/id_to_pw_aff.h`, `isl/id.h`, and `isl_aff_private.h`. It depends on id interning, piecewise affine equality/printing/reading, and the generic hmap template.

## Integration Points

The generated type supports bindings from symbolic ids to piecewise affine expressions, commonly used in AST generation, parameter substitution, and expression environments.

## Risks

Value equality is plain structural equality, not necessarily semantic equivalence under constraints. Key equality assumes ids were interned in the same context. Map read/print compatibility depends on `isl_stream_read_pw_aff()` accepting the emitted syntax.

## Test and Build Signals

Build signals are generated `isl_id_to_pw_aff_*` symbols compiling. Tests should cover insertion/lookup, map equality, plain unequal but semantically related `pw_aff` values, string round trips, and refcount cleanup.
