# Research: sources/nasm/nasmlib/strlist.c

## Purpose
Implements ordered string lists with optional uniqueness and linearization support.

## Important APIs/Data Structures
Exports `strlist_alloc`, `strlist_add`, `strlist_vprintf`, `strlist_printf`, `strlist_free`, `strlist_find`, `strlist_linearize`, and `strlist_write`. Uses `struct strlist`, `struct strlist_entry`, and an optional `hash_table`.

## Control Flow
Allocation initializes list tail and uniqueness mode. Add/printf checks the hash for existing strings in unique mode, otherwise allocates an entry, appends it, updates offsets/sizes, and inserts into hash. Linearization copies entries in order and replaces each terminal NUL with a separator.

## Dependencies
Depends on `strlist.h`, allocation helpers, `hashtbl`, and `nasm_vaxprintf`.

## Integration Points
Useful for string tables in output formats and generated metadata where order and optional deduplication both matter.

## Risks
`strlist_find` asserts unique mode. `strlist_linearize` returns a buffer sized to stored strings, but separators replace NULs, so callers need `strlist_size()` rather than `strlen`.

## Test/Build Signals
Tests should verify duplicate reuse, offsets, formatted entries, linearized separators, and freeing with/without hash contents.
