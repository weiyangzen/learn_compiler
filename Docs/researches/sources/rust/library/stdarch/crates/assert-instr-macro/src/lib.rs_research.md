# Research: sources/rust/library/stdarch/crates/assert-instr-macro/src/lib.rs

## Purpose
This file implements the `#[assert_instr]` procedural attribute macro. The macro appends a test that creates a no-mangle shim around the annotated function and asks `stdarch_test::assert` to verify that the shim's disassembly contains an expected instruction.

## Important APIs/Data Structures
- `#[proc_macro_attribute] pub fn assert_instr(attr, item)`: macro entry point.
- `Invoc`: parsed invocation containing an instruction string and named argument expressions.
- `Append<T>`: helper to re-emit selected target attributes.
- `update_type_path`: recursively substitutes generic type paths in generated shim arguments.
- External crates: `syn` for parsing, `quote` and `proc_macro2` for token construction.

## Control Flow
The macro parses the attribute into `Invoc` and the item into a `syn::Item`, requiring a function. It detects deprecated functions to add `#[allow(deprecated)]`, then returns the original item unchanged if the build is not `cfg(optimized)` or `STDARCH_DISABLE_ASSERT_INSTR` is set. Otherwise it builds a sanitized instruction suffix, constructs unique test and shim names, maps function parameters and const/type generics to supplied test values, preserves target-related attributes, selects a Windows-specific ABI when needed, and emits the original function plus a generated `#[test]` that calls `stdarch_test::assert`.

## Dependencies
The macro depends on Cargo/build-script cfg `optimized`, environment variable `STDARCH_DISABLE_ASSERT_INSTR`, optional `TARGET` on Windows, and downstream availability of `stdarch_test::assert`. It assumes annotated items are functions with bare argument identifiers and only type/const generics.

## Integration Points
Architecture intrinsic modules use this macro in tests to assert expected machine instructions. `ci/run.sh` disables LLVM merge-functions and sometimes sets `STDARCH_DISABLE_ASSERT_INSTR` so generated shims remain discoverable and target-feature variations do not produce false failures.

## Risks
The macro panics rather than returning structured errors for several unsupported forms, including non-functions, tuple/generic combinations, non-bare argument patterns, and unsupported generic kinds. ABI selection is target-sensitive, especially on Windows SIMD calling conventions. The generated shim names must remain unique and visible enough for disassembly tools.

## Test/Build Signals
Optimized downstream tests exercise the macro by generating shims and checking disassembly. Dev builds and explicit `STDARCH_DISABLE_ASSERT_INSTR` runs only compile the original item, so they provide syntax coverage but not instruction assertion coverage.
