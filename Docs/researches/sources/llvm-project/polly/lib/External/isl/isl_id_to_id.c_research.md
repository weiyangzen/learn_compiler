# Research: sources/llvm-project/polly/lib/External/isl/isl_id_to_id.c

## Purpose

`isl_id_to_id.c` instantiates isl's generic hash-map template for maps from `isl_id` keys to `isl_id` values.

## Important APIs and Data Structures

- Defines `ISL_KEY isl_id`, `ISL_VAL isl_id`, `ISL_HMAP_SUFFIX id_to_id`, and `ISL_HMAP isl_id_to_id`.
- Both key and value equality use pointer equality through `isl_id_is_equal()`.
- Printing and reading use `isl_printer_print_id()` and `isl_stream_read_id()`.
- Enables read-from-string support with `ISL_HMAP_HAVE_READ_FROM_STR`.

## Control Flow

The file only configures macros and includes `<isl/hmap_templ.c>`. The template supplies the actual map operations, ownership handling, equality, printing, parsing, and iteration functions.

## Dependencies

It includes `isl/ctx.h`, `isl/id_to_id.h`, and `isl/id.h`, and depends on the hmap template plus id printer/stream functions.

## Integration Points

The generated map is useful for id renaming, substitutions, and symbol correspondence tables across isl data structures. Pointer equality works because ids are interned in the context id table.

## Risks

Mixing ids from different contexts or bypassing interning would break pointer-equality assumptions. Since values are also ids, lifetime/refcount correctness is entirely delegated to the hmap template.

## Test and Build Signals

Build signals are generated `isl_id_to_id_*` symbols compiling and linking. Tests should cover id substitution maps, equality with shared interned ids, read/print round trips, and reference cleanup for both keys and values.
