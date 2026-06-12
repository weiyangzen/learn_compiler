# Research: sources/rust/library/coretests/tests/mem.rs

## Purpose
`mem.rs` is the top-level `core::mem` regression test module. It validates size/alignment queries, byte-level copying/transmutation, `MaybeUninit` slice initialization helpers, `offset_of!`, const memory initialization, and `DropGuard` behavior.

## Important APIs/Data Structures
- Submodules: `fn_ptr`, `trait_info_of`, and `type_info`.
- `core::mem::*`: `size_of`, `align_of`, `size_of_val`, `align_of_val_raw`, `swap`, `replace`, `transmute_copy`, `forget`, `MaybeUninit`, `DropGuard`, and `offset_of!`.
- `Bomb` and `CloneUntilPanic` are local helper types used to verify panic/drop behavior.
- `Rc` and `Cell` track whether partially initialized values and guard closures are dropped exactly once.

## Control Flow
The file is a sequence of independent `#[test]` functions. Early tests assert primitive and pointer layouts, including target-pointer-width-specific expectations. The `MaybeUninit` block checks successful writes, length mismatch panics, partial iterator fills, overfills, and unwind cleanup paths. Later tests exercise `offset_of!` across structs, unions, packed structs, projections, aliases, DST tail fields, const contexts, and address arithmetic. The final tests validate `DropGuard::new` and `DropGuard::dismiss`.

## Dependencies
- Depends on `core::mem`, `core::ptr`, `core::array`, and selected `std` support for panic catching, `Rc`, and `Cell`.
- Some tests are gated on `#[cfg(panic = "unwind")]` or target pointer width.
- Uses unstable/low-level APIs such as raw pointer metadata construction and `MaybeUninit` slice helpers.

## Integration Points
- Anchors the `mem` test module and pulls in the type-info subtests.
- Exercises compiler layout computation through `offset_of!`, const evaluation through const `MaybeUninit`, and panic runtime behavior through unwind-only tests.
- Checks standard-library contracts that unsafe code and generated layout metadata rely on.

## Risks
- The tests encode exact panic messages for several slice helper failures.
- `transmute_copy`, `assume_init`, and raw DST pointer tests are unsafe and depend on the validity of carefully constructed inputs.
- Layout-sensitive assertions must remain aligned with `repr(C)`, packed layout, DST metadata rules, and target pointer width.

## Test/Build Signals
- Built as part of `library/coretests`.
- Passing requires both runtime tests and const-evaluated assertions to compile.
- Unwind-only tests are skipped for panic-abort configurations; pointer-width-specific tests are selected by target configuration.
