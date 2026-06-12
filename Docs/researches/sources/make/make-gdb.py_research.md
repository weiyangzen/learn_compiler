# Research: sources/make/make-gdb.py

## Purpose
Installs GDB commands and pretty-printers for inspecting GNU Make data structures during debugging.

## Important APIs/data structures
Exports GDB commands `showargv` and `showlist`.  Pretty-printer classes cover `floc`, `stringlist`, `variable`, `hash_table`, `variable_set`, and `variable_set_list`; helper functions include `getType`, `isNullptr`, and `build_pretty_printer`.

## Control flow
When sourced by GDB, the module registers commands immediately, memoizes type lookups, walks null-terminated arrays and linked lists on command invocation, and registers a `RegexpCollectionPrettyPrinter` with `replace=True`.

## Dependencies
Requires GDB's Python API, GNU Make debug symbols/types, and global symbols such as `hash_deleted_item`, `init_hash_global_variable_set`, and `global_variable_set` for some printers.

## Integration points
A developer can source this script in a GDB session attached to a GNU Make binary to inspect internal variables, hash tables, and linked lists in a readable form.

## Risks
Printers are tightly coupled to C struct field names.  Null-pointer casting through `unsigned long long` may be unsuitable on unusual pointer models, and missing debug symbols cause lookup failures.

## Test/build signals
In GDB, `showargv argv`, `showlist <ptr>`, and printing representative GNU Make structures should produce formatted output without Python exceptions.
