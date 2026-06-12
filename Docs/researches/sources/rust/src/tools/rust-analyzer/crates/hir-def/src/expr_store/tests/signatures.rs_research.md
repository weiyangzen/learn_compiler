# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/tests/signatures.rs

## Purpose

`signatures.rs` tests lowering and pretty-printing of item signatures into HIR signature stores. It checks structs, functions, generic params, where clauses, argument-position impl Trait lowering, higher-ranked bounds, and extern block ABI handling.

## Important APIs and Data Structures

- `lower_and_print` is the central harness for parsing fixtures, finding module items, printing signatures, and comparing expect output.
- The tests exercise `print_signature`, `GenericDefId`, `ModuleDefId`, `StructSignature`, `FunctionSignature`, and related expression stores.
- Expected output uses `expect_test::Expect`.

## Control Flow

The harness builds a `TestDB` from a fixture, resolves the test crate root module, iterates top-level scope entries, filters signature-capable items, calls `print_signature`, and joins the printed output. Individual tests feed fixtures for struct fields/defaults/visibility, function generics and return types, impl Trait placement, regression cases, and extern ABIs.

## Dependencies

The file depends on `expect_test`, `test_fixture`, `DefDatabase`, `nameres::crate_def_map`, `Edition`, `GenericDefId`, `ModuleDefId`, and the pretty-printer in `expr_store/pretty.rs`.

## Integration Points

These tests connect parser/item-tree signatures, signature lowering, generic parameter storage, type-ref printing, and the expression-store pretty-printer. They also act as regression tests for signature-specific lowering paths that do not require full body lowering.

## Risks

Impl Trait in argument position has restrictions that differ from return position and associated type bindings; tests encode which nested positions are accepted or represented. ABI output is sensitive to `ExternAbi` display behavior. The harness only walks top-level scope entries, so adding nested signature expectations would require helper changes.

## Test/Build Signals

Signals are passing expect tests for `structs`, `functions`, `argument_position_impl_trait_functions`, `regression_21138`, and `extern_block_abi`. Failures usually indicate changed signature lowering, type-ref representation, generic-bound handling, or pretty-printer formatting.
