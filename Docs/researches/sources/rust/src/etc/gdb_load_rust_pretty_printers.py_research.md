# Research: sources/rust/src/etc/gdb_load_rust_pretty_printers.py

## Purpose

This loader script initializes Rust pretty-printer support inside GDB. It adds its containing directory to Python's import path, imports the Rust GDB lookup module, and registers the pretty-printer collection against the current object file or, as a fallback, the selected inferior's program space.

## Important APIs/Data Structures

- `self_dir = path.dirname(path.realpath(__file__))` locates the script directory.
- `sys.path.append(self_dir)` lets GDB's embedded Python import sibling modules such as `gdb_lookup.py`, `gdb_providers.py`, and `rust_types.py`.
- `gdb.current_objfile()` is the preferred registration target.
- `gdb.selected_inferior().progspace` is the fallback target when there is no current object file.
- `gdb_lookup.register_printers(...)` performs the actual pretty-printer registration.

## Control Flow

The script executes at import/source time. It first updates `sys.path`, then imports `gdb` and `gdb_lookup`. It attempts to register printers on `gdb.current_objfile()`. If that raises any exception, it registers them on the selected inferior's program space instead.

## Dependencies

- GDB's embedded Python environment and `gdb` module.
- Sibling module `gdb_lookup.py`, which provides `register_printers`.
- Sibling provider and type-classification modules imported transitively by `gdb_lookup.py`.

## Integration Points

- Used by Rust's GDB wrapper scripts or manual GDB `source` commands.
- Bridges GDB startup configuration to the actual Rust pretty-printer implementation.
- Supports both object-file-scoped and program-space-scoped printer registration, which matters when sourcing after GDB initialization.

## Risks

- The broad `except Exception` hides the specific reason current-object registration failed. It is intentional for compatibility, but can also mask unexpected errors.
- Appending to `sys.path` may duplicate entries if sourced multiple times.
- Registration depends on sibling files being present in the same directory as this loader.
- If neither `current_objfile()` nor `selected_inferior().progspace` is usable, the script fails during sourcing.

## Test/Build Signals

- There is no standalone test harness in this file.
- Smoke validation is launching GDB through Rust's wrapper or sourcing this file manually, then printing standard Rust values such as `String`, `Vec`, `Option`, `HashMap`, or `BTreeMap`.
- Failures usually appear as import errors, GDB Python exceptions, or unformatted Rust values in debugger output.
