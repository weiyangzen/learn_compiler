# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/consteval/tests.rs

## Purpose

This file is the main fixture-driven test suite for constant evaluation. It validates that `db.const_eval` can evaluate a broad range of Rust constructs to the expected memory bytes or expected failures.

## Important APIs/Data Structures

- `check_number` evaluates a fixture's `const GOAL` and compares allocation bytes to an `i128` answer.
- `check_str` interprets an evaluated string fat pointer through the `MemoryMap`.
- `check_answer` is the common evaluation harness for fixtures with one or many files.
- `check_fail` asserts that evaluation fails with an expected `ConstEvalError`.
- `pretty_print_err` renders MIR lower/eval errors for test diagnostics.
- `eval_goal` locates the `GOAL` const in the last fixture file and calls `db.const_eval`.
- The module imports and re-exports `intrinsics` tests through `mod intrinsics`.

## Control Flow

Each test builds a `TestDB` from inline fixture text, attaches the database, finds `const GOAL`, evaluates it with empty generic arguments, and checks either raw bytes, string memory, or a simplified error. Fixtures can request `minicore` capabilities, define multiple files/crates, and include local traits, impls, statics, functions, and unsafe operations needed by the scenario.

The test inventory covers arithmetic, bit operations, floating point, casts, raw pointers, alignment, locals, references, autoderef, overloaded deref/index/binop, function calls, traits, generics, `impl Trait`, conditionals, loops, for loops, ranges, recursion, structs, unions, tuples, pattern matching, let-else, destructuring, match guards, niche layouts, options, closures, fn traits, dynamic traits, unsizing, boxes, arrays/indexing, strings and byte strings, constants, statics, enums, const loops, associated consts, const generics, associated types, execution limits, allocation limits, type errors, unsized fields/locals, and recursive ADTs.

## Dependencies

The file depends on `TestDB`, `test_fixture::WithFixture`, `test_utils::skip_slow_tests`, `hir_def::signatures::ConstSignature`, `hir_expand::EditionedFileId`, MIR error types, next-solver allocation/generic args, display target formatting, tracing setup, and the consteval module under test.

## Integration Points

These tests are the primary integration check between HIR lowering, type inference, trait solving, MIR lowering, MIR interpretation, memory maps, layouts, and const-eval query plumbing. Many fixtures rely on `minicore` to supply core traits and lang items, so failures can indicate changes in either consteval or core test scaffolding.

## Risks

Because tests compare raw allocation bytes, they are sensitive to target layout, endianness assumptions, and padding helpers. Some tests intentionally use unsafe pointer/memory operations, so regressions can be hard to localize without pretty-printed errors. Slow execution-limit tests are skipped when `skip_slow_tests` is active, leaving partial coverage in fast test runs. One anonymous const block test is marked `should_panic`, documenting known incomplete behavior.

## Test/Build Signals

The file itself is test coverage. Run `cargo test -p hir-ty consteval` for this suite. Strong signals are expected successes for `GOAL` evaluation, expected `MirLowerError`/`MirEvalError` failures, and stable memory-map interpretation for string and pointer tests.
