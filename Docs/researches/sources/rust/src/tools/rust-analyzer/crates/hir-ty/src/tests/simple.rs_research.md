# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/simple.rs

## Purpose

This file is the broad "simple" inference regression suite for `hir-ty`. It exercises expression and pattern type inference across basic Rust syntax, ADTs, literals, operators, references, autoderef, generics, associated constants, type aliases, const/static bodies, closures and coroutine/generator forms, destructuring assignment, macro hygiene, inline consts, assembly, proc macro visibility, signature inference, and many named regressions.

Although the file is a test module, it is a central integration surface for the inference engine because each fixture drives the same lowering, name resolution, type inference, adjustment, and diagnostic paths used by rust-analyzer on real code.

## Important APIs and Data Structures

- `check_types` validates inline `//^` type markers in Rust fixtures.
- `check_infer` compares full inference snapshots against `expect_test::expect!` baselines.
- `check_no_mismatches` asserts that a fixture infers without type mismatch diagnostics.
- `check_infer_with_mismatches` validates both inferred expression types and mismatch diagnostics.
- `check` is used for fixture comments that include explicit expected type or diagnostic annotations.
- The fixtures define many local Rust data structures: enums, structs, unions, tuple structs, generic types, trait-like minicore shims, closures, coroutines, generators, const generics, and macro expansions.

The expected output data is mostly expression text ranges mapped to inferred types, plus explicit mismatch comments for negative cases.

## Control Flow

Each `#[test]` builds an in-memory fixture string and passes it to one of the harness helpers. The harness parses fixture files, applies minicore directives when present, lowers HIR bodies, runs inference, and compares observed output with inline markers or `expect!` snapshots.

The file is organized as a long sequence of independent tests. Early tests cover elementary inference for literals, paths, structs, enums, unions, references, unary/binary operations, method calls, tuples, arrays, generics, associated constants, type aliases, and const/static bodies. Later sections cover closure return and capture kinds, coroutine/generator inference, async blocks, loop and break result types, generic defaults, operator overloads, const params, boxed self receivers, destructuring assignment, casts, macro hygiene, builtins such as `format_args!` and `offset_of!`, inline consts, asm handling, proc macro path behavior, and recent regressions.

Failure control flow is intentionally explicit: tests that expect an invalid program use mismatch-aware helpers, while valid smoke tests use no-mismatch helpers to catch accidental diagnostics.

## Dependencies

The file imports `expect_test::expect`, `crate::tests::check_infer_with_mismatches`, and sibling test harness helpers from `super`. The fixtures depend on the rust-analyzer test fixture format, including `//- minicore:` directives, multi-file fixtures, crate dependency directives, edition directives, and inline type marker comments.

Behavior under test depends on much of `hir-ty`: body lowering, name resolution, primitive type lowering, type and const inference, method resolution, trait obligations, autoderef/autoref, coercions, closure/coroutine analysis, macro expansion hygiene, and diagnostic mismatch reporting.

## Integration Points

- Validates the public test harness used by many other `hir-ty` tests.
- Provides regression coverage for inference output formatting consumed by `expect_test`.
- Exercises minicore integration for language items such as ranges, futures, fn traits, copy/clone, deref, unsize/coerce-unsized, try traits, and builtins.
- Touches closure capture analysis through tests such as capture kind inference and closure-to-fn-pointer rejection.
- Covers path and pattern integration with qualified paths, associated types, enum variants, destructuring assignment, and macro-expanded identifiers.

## Risks

- The file is large and heterogeneous, so unrelated inference changes can alter many baselines at once.
- Snapshot tests are range-sensitive; parser, formatter, or fixture text edits can require broad expectation updates even when semantic behavior is unchanged.
- Minicore directives hide substantial dependencies. A fixture that omits a needed minicore item may test fallback/error behavior rather than the intended feature.
- Some tests encode current limitations or regressions. Updating them without checking intent can accidentally bless a solver or lowering bug.
- Many fixtures use local definitions that mimic standard library traits; small changes to trait solving, lang item lookup, or built-in impl behavior may produce cascading type differences.

## Test/Build Signals

The file itself is a Rust test module. Build success confirms the test harness APIs still compile. Behavioral signal comes from running the `hir-ty` crate tests and seeing these `#[test]` cases pass. Strong signals include stable `expect!` snapshots, no unexpected mismatch diagnostics in `check_no_mismatches`, correct inline marker resolution in `check_types`, and preserved negative diagnostics in mismatch-aware tests.
