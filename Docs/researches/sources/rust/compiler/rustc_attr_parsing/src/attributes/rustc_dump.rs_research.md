# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/rustc_dump.rs

## Purpose
Parses internal `rustc_dump_*` attributes that request debug output for compiler internals such as def paths, layouts, predicates, variances, vtables, and lifetime defaults.

## Important APIs/data structures
Most parsers are no-args markers. `RustcDumpLayoutParser` combines `RustcDumpLayoutKind` items from list arguments. `RustcDumpDefPathParser` and `RustcDumpSymbolNameParser` are single parsers that validate no args while preserving spans.

## Control flow
No-args markers go through the shared adapter. Dump-layout parsing requires a list and maps identifiers like `align`, `backend_repr`, `debug`, `homogeneous_aggregate`, and `size` into enum variants while rejecting literals or unknown identifiers.

## Dependencies
Uses `RustcDumpLayoutKind`, `Target`, `MethodKind`, parser prelude, and target checking.

## Integration points
Compiler debug/test infrastructure reads these attributes to print internal data during compilation.

## Risks
Many markers have broad but slightly different target lists; mismatches can make debug attributes silently unavailable on desired items.

## Test/build signals
Cover each dump marker target, no-arg validation, dump-layout option parsing, unknown layout options, duplicate/combined layout attributes, and expected debug output in UI tests.
