# Research: sources/rust/src/etc/lldb_lookup.py

## Purpose
This file is the lightweight dispatch layer for Rust LLDB pretty-printing. It maps an `lldb.SBValue` or `lldb.SBType` to the correct synthetic provider while keeping lookup work minimal because LLDB may call these functions once per displayed value.

## Important APIs/data structures
The main entry point is `synthetic_lookup(valobj, _dict)`, which returns provider instances from `lldb_providers.py`. `classify_rust_type(type, is_msvc)` classifies raw LLDB type metadata into `RustType` values from `rust_types.py`. `classify_hashmap`, `classify_hashset`, and `arc_synthetic` are targeted adapter functions for standard-library containers and `Arc`.

## Control flow
HashMap and HashSet dispatch first distinguish old std layout from hashbrown-backed layout using `is_hashbrown_hashmap`, which checks field count. General lookup computes whether the debug info appears MSVC-like by checking for a `.debug_info` section, classifies the type, and selects struct, tuple, enum, pointer-indirection, empty, or default providers. Clang-encoded enums get an additional summary registration in the Rust LLDB category before returning `ClangEncodedEnumProvider`.

## Dependencies
The file depends on the LLDB Python module, provider classes from `lldb_providers.py`, and classification helpers/constants from `rust_types.py`. It also relies on LLDB concepts such as `SBValue`, `SBType`, `SBTypeSummary`, `SBTypeCategory`, sections, fields, and type classes.

## Integration points
`rust-lldb` imports this script before loading `lldb_commands`, and those commands refer back to the lookup functions by name. The provider objects returned here implement LLDB's synthetic-children protocol, so downstream display behavior is controlled by `lldb_providers.py`.

## Risks
The MSVC detection is a heuristic based on the absence of a GNU `.debug_info` section and may fail for unusual split-debug-info setups. Field-name assumptions such as `<<variant>>`, `$variants$`, and hash map layout counts are tightly coupled to Rust debuginfo and standard-library layout changes. The enum summary registration mutates the Rust LLDB category at lookup time, which is deliberate but depends on exact summary function string matching.

## Test/build signals
There are no local tests in this file. Useful validation is interactive LLDB display of structs, tuples, enums, pointers, `HashMap`, `HashSet`, and `Arc` across GNU and MSVC debug-info styles, plus any Rust debugger UI tests that exercise `rust-lldb`.
