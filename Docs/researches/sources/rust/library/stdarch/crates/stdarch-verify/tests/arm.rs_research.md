# Research: sources/rust/library/stdarch/crates/stdarch-verify/tests/arm.rs

## Purpose

This test verifies Rust ARM, AArch64, NEON, and SVE intrinsic metadata against the official ARM intrinsic JSON dataset and checks that public intrinsics have runtime test coverage where expected.

## Important APIs/Data Structures

- Local `Function` mirrors the metadata emitted by `stdarch_verify::arm_functions!`.
- `Type` models primitives, pointers, enums, generic parameters, NEON aggregate vectors, SVE predicate/vector tuple types, and `Never`.
- Many `static Type` constants provide stable addresses for generated metadata and parsed reference metadata.
- `Intrinsic`, `JsonIntrinsic`, and `ReturnType` represent parsed reference JSON.
- `SKIP_ASSERT_INSTR_TESTS` and `SKIP_RUNTIME_TESTS` encode known exceptions.

## Control Flow

The macro invocation `stdarch_verify::arm_functions!(static FUNCTIONS)` expands at compile time into a static slice of Rust intrinsic metadata. The `verify_all_signatures` test loads `intrinsics_data/arm_intrinsics.json`, parses it into a map, iterates Rust functions, checks runtime test coverage with SVE/load-store exceptions, skips known non-NEON or undocumented intrinsics, looks up matching ARM reference entries, and calls `matches()` to compare return types, argument types, const-immediate markers, and listed instruction metadata.

`parse_intrinsic()` normalizes bracketed ARM names, parses return and argument strings, detects const arguments, and keeps the first listed instruction. `parse_ty()` handles pointer constness in both west-const and east-const forms before delegating to a large `parse_ty_base()` table.

## Dependencies

The test depends on the `stdarch-verify` proc macro, `serde` derive, `serde_json`, the included `arm_intrinsics.json` fixture, and local type names emitted by the macro. It depends indirectly on `core_arch` source layout because macro expansion reads ARM-related source files.

## Integration Points

This is the main ARM consumer of the proc macro metadata. It bridges three surfaces: Rust intrinsic declarations in `core_arch`, runtime tests discovered by function naming conventions, and ARM's reference intrinsic data. It also codifies exceptions for DSP, saturation, MTE, random, and other intrinsics not represented in the official NEON JSON path.

## Risks

The file contains a very large manual type table, so new ARM/SVE types require synchronized updates in both macro type emission and JSON type parsing. Instruction comparison is mostly disabled because reference instruction listings are not reliable enough across compilers, leaving signature and coverage checks as the stronger signals. Skip lists can grow stale and may hide missing runtime coverage.

## Test/Build Signals

The test fails with printed diagnostics for missing runtime tests, missing ARM definitions, return mismatches, argument-length or argument-type mismatches, const-argument mismatches, and missing `assert_instr` metadata. Passing indicates the Rust public ARM intrinsic surface is broadly aligned with the reference JSON and local test coverage policy.
