# Research: sources/rust/compiler/rustc_symbol_mangling/src/test.rs

## Purpose
This file implements a compiler-internal test hook that emits diagnostics containing symbol names, demangled names, and def paths for items annotated with rustc-only dump attributes.

## Important APIs/Data Structures
- `dump_symbol_names_and_def_paths` walks crate HIR owners.
- Attributes are discovered with `find_attr!` for `RustcDumpSymbolName` and `RustcDumpDefPath`.
- `Instance::new_raw`, `GenericArgs::identity_for_item`, and `tcx.symbol_name` compute the test symbol.
- `rustc_demangle::try_demangle` provides normal and alternate demangled diagnostics.
- `with_no_trimmed_paths!` ensures complete def-path output.

## Control Flow
The function returns immediately unless the `rustc_attrs` feature is enabled. It then runs inside `tcx.dep_graph.with_ignore`, iterates over all HIR owners except the crate owner, and emits errors at attribute spans. For symbol-name dumps it builds an identity-args instance with erased/anonymized regions, queries the mangled name, emits `symbol-name(...)`, and optionally emits demangled forms. For def-path dumps it emits `def-path(...)`.

## Dependencies
The file depends on HIR crate item iteration, rustc attribute lookup, type context printing helpers, generic args, instances, diagnostics, and the rustc-demangle crate.

## Integration Points
This is used by compile-fail or UI tests that intentionally trigger diagnostics and compare emitted symbol/def-path strings. It exercises the same query path used by codegen while exposing results in test output.

## Risks
- The hook is gated on `rustc_attrs`; tests must enable that feature or no diagnostics are emitted.
- Diagnostics are emitted as errors, so the mechanism is test-only.
- Identity args do not model every monomorphized instance, but they are suitable for def-path and many symbol-name stability tests.

## Test/Build Signals
Primary signals are UI tests using `#[rustc_dump_symbol_name]` or `#[rustc_dump_def_path]`. Demangling output also indirectly checks that generated names are accepted by rustc-demangle.
