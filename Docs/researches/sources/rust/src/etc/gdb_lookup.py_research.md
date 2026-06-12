# Research: sources/rust/src/etc/gdb_lookup.py

## Purpose

This module connects GDB values to Rust-specific pretty-printer providers. It classifies a `gdb.Value`'s type using Rust type-shape recognition, maps that classification to a provider class, and exposes a `register_printers` function used by the GDB loader script.

## Important APIs/Data Structures

- `register_printers(objfile)` appends the module-level `printer` to an object file or program space.
- `gdb_version` parses `gdb.VERSION` to handle older GDB behavior.
- `is_hashbrown_hashmap(hash_map)` distinguishes older and newer hash map layouts.
- `classify_rust_type(type)` delegates struct and union classification to `rust_types.classify_struct` and `rust_types.classify_union`.
- `check_enum_discriminant(valobj)` guards older enum printing against invalid discriminants.
- `PrintByRustType` adapts a provider callable into a `gdb.printing.SubPrettyPrinter`.
- `RustPrettyPrinter` stores a `type_map` from `RustType` enum values to subprinters and dispatches in `__call__`.
- The module-level `printer` registers providers for Rust standard library types such as strings, slices, vectors, deques, maps, sets, `Rc`, `Arc`, `Cell`, `Ref`, `RefCell`, and non-zero numbers.

## Control Flow

At import time, the module imports provider classes and type classifiers, parses the GDB version, defines helper functions/classes, constructs `RustPrettyPrinter("rust")`, and populates it with Rust type mappings. Enum printing is only added for GDB versions older than 7.12, where built-in Rust enum support needed help.

When GDB asks the printer to handle a value, `RustPrettyPrinter.__call__` classifies the value's type. If the resulting `RustType` is present in `type_map`, the matching subprinter invokes its provider. If no classification matches, it returns `None` so GDB can continue normal printing or try other printers.

Hash maps and sets flow through helper functions because Rust's standard library changed layout over time. The helper chooses either the current hashbrown provider or the older hash map provider.

## Dependencies

- GDB Python modules `gdb` and `gdb.printing`.
- Python `re` for version parsing.
- Sibling module `gdb_providers.py` for provider implementations.
- Sibling module `rust_types.py` for Rust type classification and the `RustType` enum.
- Internal Rust standard library debug layouts, which are not stable API.

## Integration Points

- Called by `gdb_load_rust_pretty_printers.py`.
- Supplies the central pretty-printer object that GDB stores in `objfile.pretty_printers`.
- Decouples type detection from provider rendering so layout-specific code lives primarily in `gdb_providers.py`.

## Risks

- `gdb_version[0]` and `[1]` assume version parsing succeeded; unusual `gdb.VERSION` formats could break import-time setup.
- `from gdb_providers import *` makes provider dependencies implicit.
- Type classification must stay synchronized with Rust compiler and standard library debug info naming.
- Hash map layout detection by field count is a compatibility heuristic, not a semantic contract.
- Invalid or optimized-out debug values can still cause provider exceptions after dispatch.

## Test/Build Signals

- No direct repository test is embedded in this file.
- Validation is debugger-based: source the loader, instantiate representative Rust values, and check that GDB chooses the expected subprinter.
- Regression signals include provider import errors, missing printer registrations, wrong classification, or exceptions while printing standard library values.
