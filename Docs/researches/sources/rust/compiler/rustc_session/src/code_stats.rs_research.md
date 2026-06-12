# Research: sources/rust/compiler/rustc_session/src/code_stats.rs

## Purpose
This file records and prints type-size information for compiler diagnostics and reporting, including variant layouts, field offsets, padding, and overall size/alignment.

## Important APIs/Data Structures
`VariantInfo` stores optional variant name, size kind, size, alignment, and fields. `FieldInfo` stores field kind, name, offset, size, alignment, and optional type name. `SizeKind`, `FieldKind`, and `DataTypeKind` classify layout records. `TypeSizeInfo` stores the whole type entry. `CodeStats` owns a lock-protected `FxHashSet<TypeSizeInfo>`.

## Control Flow
`record_type_size` converts `Align` and `Size` values into bytes, sorts non-coroutine variants largest-first while preserving order for ties, and inserts the resulting `TypeSizeInfo` into the set. `print_type_sizes` locks the set, sorts records by decreasing overall size and then description, prints a header for each type, prints optional discriminant size, sorts cloned fields by offset and size, emits padding and field lines, and finally reports end padding.

## Dependencies
The file depends on `rustc_abi::{Align, Size}`, `FxHashSet`, `Lock`, `Symbol`, and standard comparison/formatting. It uses stdout printing directly.

## Integration Points
Compiler layout computation can call `record_type_size`; later reporting uses `print_type_sizes` for `print-type-size`-style output. The public `type_sizes` field is explicitly available for external tools.

## Risks
The set de-duplicates by full `TypeSizeInfo`, so repeated or slightly different records can affect output. Padding computation assumes sorted fields and can panic if `max_variant_size` exceeds `overall_size`. Direct stdout output couples formatting to downstream tests/tools. Coroutine variants are not resorted, preserving yield-point order by assumption.

## Test/Build Signals
No direct tests are in this file. Signals come from compiler UI tests or tooling that consumes printed `print-type-size` output, plus build validation of layout data conversions from `rustc_abi`.
