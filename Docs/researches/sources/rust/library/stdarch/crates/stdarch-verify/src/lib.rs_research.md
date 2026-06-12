# Research: sources/rust/library/stdarch/crates/stdarch-verify/src/lib.rs

## Purpose

This proc macro crate discovers public intrinsic functions from stdarch source trees and expands them into static metadata arrays for verification tests.

## Important APIs/Data Structures

- Proc macros `x86_functions!`, `arm_functions!`, and `mips_functions!` call a shared `functions()` helper with architecture directory roots.
- `functions()` walks source files, parses them with `syn`, extracts public functions, detects matching `test_*` functions, and emits `Function { ... }` literals into the caller's item.
- `to_type()` maps Rust type syntax into caller-visible `Type` constants such as x86 vector types, ARM NEON/SVE types, MIPS vector types, primitive scalars, pointers, references, tuples, generic parameters, and `!`.
- Attribute helpers extract `#[cfg_attr(..., assert_instr(...))]`, `#[target_feature(enable = ...)]`, docs, and const-argument attributes.

## Control Flow

Macro expansion starts from the invoking crate's input token stream, finds the stdarch root as the parent of `CARGO_MANIFEST_DIR`, recursively parses configured directories while skipping `test.rs`, drains top-level functions and one level of inline module functions, records all `test_` names, filters to public functions, derives argument and return metadata, folds legacy const generics back into argument order, and expands to `<input>: &[Function] = &[...]`.

## Dependencies

The crate depends on `syn` for parsing files and attributes, `quote` and `proc_macro2` for code generation, and `std::fs` for reading source files. It also depends on the caller defining compatible `Function` and `Type` names matching the emitted tokens.

## Integration Points

`tests/arm.rs` invokes `stdarch_verify::arm_functions!(static FUNCTIONS)`, which requires this macro to emit metadata compatible with that test's local `Function` and `Type` definitions. Similar consumers can invoke the x86 and MIPS macros. Attribute extraction integrates with `assert-instr-macro` syntax without directly depending on that crate's parser.

## Risks

The type mapper is a large hard-coded table and panics on unsupported paths, path arguments, arrays, slices, or unresolved multi-segment paths. Function discovery only descends into inline modules one level after parsing each file and skips external modules unless they are separate files reached by `walk()`. The custom `assert_instr` parser recognizes only the expected `cfg_attr` shape, so attribute syntax changes can lose instruction metadata.

## Test/Build Signals

Compile-time macro panics expose unsupported syntax or missing source directories. Verification test failures after successful expansion indicate semantic mismatches such as argument types, return types, required const markers, missing runtime tests, or stale reference data.
