# Research: sources/rust/src/etc/lldb_providers.py

## Purpose
This file implements Rust LLDB summary providers and synthetic children providers. It translates Rust compiler debuginfo and standard-library layouts into readable LLDB views for aggregates, enums, strings, slices, vectors, maps, reference-counted pointers, cells, refs, and nonzero numbers.

## Important APIs/data structures
`LLDBOpaque` is a marker for LLDB bookkeeping dictionaries. `ValueBuilder` creates synthetic integer `SBValue`s with target byte order and pointer size. Provider classes implement LLDB methods such as `num_children`, `get_child_index`, `get_child_at_index`, `update`, `has_children`, and sometimes `get_type_name` or `get_value`. Important families include `StructSyntheticProvider`, `TupleSyntheticProvider`, `ClangEncodedEnumProvider`, `MSVCEnumSyntheticProvider`, `StdVecSyntheticProvider`, `StdSliceSyntheticProvider`, `StdVecDequeSyntheticProvider`, `StdOldHashMapSyntheticProvider`, `StdHashMapSyntheticProvider`, `StdRcSyntheticProvider`, `StdCellSyntheticProvider`, and `StdRefSyntheticProvider`.

## Control flow
Summary functions read child fields or process memory and return strings for aggregate, string, path, slice, enum, `Rc`, `Ref`, and `NonZero` displays. Synthetic providers cache layout details in `update`, report child counts, and materialize child `SBValue`s by name, index, data, offset, or address. MSVC-specific paths recover template arguments from encoded type names when LLDB cannot provide `template_args`, and enum providers decode discriminants via static fields or Clang-encoded variant containers.

## Dependencies
The file depends on LLDB Python APIs including `SBValue`, `SBType`, `SBData`, `SBError`, basic types, format constants, and type flags. It imports `is_tuple_fields` from `rust_types.py` and uses Rust standard-library field names and historical layout details as an implicit contract.

## Integration points
`lldb_lookup.py` selects these classes and functions from LLDB type lookup hooks. `lldb_commands` is expected to bind Rust type-name recognizers to these providers. `rust-lldb` ensures this module is importable from the sysroot's `lib/rustlib/etc`.

## Risks
Most providers are layout-sensitive and can break when Rust standard-library internals or debuginfo encodings change. Some paths include backcompat branches, which reduces but does not eliminate this risk. Memory-reading summaries can fail on invalid pointers or inaccessible process memory. MSVC enum support depends on newer LLDB static-field APIs and intentionally falls back to less informative output on older LLDB versions. Hash map iteration reconstructs bucket layouts and control bytes, so off-by-one or layout drift can produce incorrect children.

## Test/build signals
There are no direct unit tests in this file. Build-time syntax checking can catch Python errors, but meaningful validation requires LLDB sessions over Rust programs containing representative values. Important smoke cases include UTF-8 and non-UTF paths, empty and non-empty sequences, old and hashbrown maps, MSVC PDB targets, 128-bit enum discriminants, `Rc`/`Arc` counts, and `RefCell` borrow states.
