# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/layout/tests.rs

## Purpose
This file defines integration-style unit tests for layout computation. It builds in-memory rust-analyzer fixtures, asks `db.layout_of_ty` for a `Goal` type or expression type, and compares the computed size/alignment against Rust's own `std::mem` result on the current host target.

## Important APIs/data structures
- `current_machine_target_data` retrieves rustc target data through `project_model::toolchain_info`.
- `eval_goal` finds a `Goal` ADT or type alias in a fixture and returns its computed `Layout`.
- `eval_expr` infers the type of a local binding named `goal` in a generated `main` function and computes that layout.
- `check_size_and_align`, `check_size_and_align_expr`, and `check_fail` are test assertions.
- `size_and_align!` and exported `size_and_align_expr!` generate paired native Rust and rust-analyzer checks.

## Control flow
Each test macro embeds the tested Rust code twice: once as real Rust compiled in the test function for `std::mem` size/alignment, and once as a rust-analyzer fixture. The fixture includes the host target data layout and optional minicore. `eval_goal` resolves declarations named `Goal`, builds the corresponding type or instantiates a type alias, gets the trait environment, and calls `layout_of_ty`. `eval_expr` finds `main`, locates the `goal` binding, retrieves inference results, and computes layout for the inferred binding type.

## Dependencies
The tests depend on `TestDB`, `WithFixture`, `Body`, signature APIs, module scopes, inference results, `ParamEnvAndCrate`, target-data loading, `triomphe::Arc`, and the parent `layout` module. The sibling `closure` module adds closure-specific expression tests and uses the exported macro.

## Integration points
These tests exercise the full path from parsing fixtures through name resolution, type lowering, inference, trait environment construction, const evaluation, target layout parsing, and layout calculation. They cover ADTs, representation attributes, generics, associated types across crates, SIMD, RPIT, async/future-related expression layouts, unsized references, enums, primitives, tuples, niches, const lengths, and discriminants.

## Risks
The expected values come from the current host compiler and target, so tests can be platform-sensitive. Some cases use minicore and fixture synthesis, which may differ from a full std/core environment. Ignored or FIXME-covered tests document incomplete pattern/non-zero/non-null behavior.

## Test/build signals
This file is itself the main test signal for `layout.rs` and `layout/adt.rs`. Passing tests indicate computed sizes and alignments match the host compiler for the covered cases; failing tests usually expose drift in layout calculation, type lowering, inference, const evaluation, or target data parsing.
