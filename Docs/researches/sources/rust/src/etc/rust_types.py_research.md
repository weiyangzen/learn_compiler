# Research: sources/rust/src/etc/rust_types.py

## Purpose
This module centralizes Rust type classification for debugger pretty printers. It defines Rust-specific type categories and regex recognizers used by GDB/LLDB support code.

## Important APIs/data structures
`RustType` enumerates generic shapes such as structs, tuples, variants, enums, unions, empty types, indirections, and standard-library types. Regex constants recognize common std/core/alloc names such as `String`, `str`, slices, `Vec`, `VecDeque`, maps, sets, `Rc`, `Arc`, `Cell`, `Ref`, `RefCell`, `NonZero`, `Path`, and `PathBuf`. `ENCODED_ENUM_PREFIX`, `ENUM_DISR_FIELD_NAME`, and `ENUM_LLDB_ENCODED_VARIANTS` define debuginfo marker names.

## Control flow
`classify_struct` first handles empty structs, then standard-library regexes, then encoded enum marker fields, tuple field names, and finally normal structs. `classify_union` distinguishes empty unions, singleton and regular enums represented through unnamed union fields, compressed enums with the encoded prefix, and real unions. `is_tuple_fields` recognizes Rust tuple field naming by requiring every field name to start with `__` followed by digits.

## Dependencies
The module uses Python `Enum`, `typing.List`, and `re`. Its field inputs are intentionally generic, but in practice they are LLDB or GDB field objects with `name` properties.

## Integration points
`lldb_lookup.py` imports the enum, marker constants, `is_tuple_fields`, and `classify_union`. The GDB pretty-printer side can also share the same type categories and regexes for consistent recognition.

## Risks
Regexes are coupled to compiler-emitted type names and standard-library module paths. New layout paths, renamed fields, or changed enum encodings can cause fallback to generic display. `is_tuple_fields` treats an empty field list as true if called directly, so callers must handle emptiness before tuple classification, as `classify_struct` does.

## Test/build signals
There are no local tests here. Useful validation is a small matrix of type names and field lists for each `RustType`, plus integrated debugger display checks for std types, tuples, and enum encodings.
