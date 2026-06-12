# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir/eval/tests.rs

## Purpose

This file is the regression and behavior test suite for rust-analyzer's MIR interpreter. It builds small fixture crates, lowers `main` to MIR, runs `interpret_mir`, and asserts successful execution, panic payloads, interpreter errors, and captured stdout/stderr.

The covered scenarios are broad because the interpreter is fed by many compiler subsystems: ABI handling, panic formatting, drop glue, overloaded traits, slices, closures, iterators, generic impls, syscalls, POSIX shims, string comparison, deref coercions, trait-object projections, and formatting machinery.

## Important APIs/Data Structures

- `eval_main(db, file_id)` locates `fn main`, builds its identity generic arguments, and calls `interpret_mir`.
- `check_pass`, `check_pass_and_stdio`, `check_panic`, and `check_error_with` are the main fixture helpers.
- `TestDB::with_single_file`, `WithFixture`, `EditionedFileId`, and `attach_db` provide the test database and source fixture setup.
- `MirEvalError` and `interpret_mir` are the interpreter-facing API under test.
- Test fixtures define small Rust programs with `#[test] fn main()` or direct `fn main()` bodies and use `should_not_reach` panics as semantic guards.

## Control Flow

Each helper creates a test database, attaches it to the current execution context, finds the module for the fixture file, resolves the `main` function, and obtains the function signature so identity generic arguments can be passed into the interpreter. Successful helpers assert that `interpret_mir` returns `Ok(())`; stdio helpers additionally compare captured output. Panic helpers expect a `MirEvalError::Panic` containing the requested message, while error helpers delegate custom matching logic to the caller.

Individual tests then exercise specific interpreter and lowering paths. Drop tests validate destructor ordering and `ManuallyDrop`; call tests validate extern C ABIs, generic trait methods, overloads, and closure state; memory tests cover slice indexing, `memcmp`, string equality, and concrete allocations; host API tests cover `write`, `getenv`, pthread TLS, and syscalls; regression tests protect known issues around trait objects, deref, const generics, and format arguments.

## Dependencies

- Depends on the MIR evaluator implementation through `interpret_mir`.
- Depends on lowering, inference, monomorphization, const evaluation, layout, and trait solving because the fixtures are compiled through normal rust-analyzer database queries.
- Uses fixture support from `test_fixture` and `test_db::TestDB`.
- Uses HIR definition lookup via module scopes and function signatures.
- Uses interpreter-side stdio and host-call emulation for POSIX/syscall-oriented tests.

## Integration Points

- Provides end-to-end coverage for `db.mir_body`, monomorphized MIR, and the interpreter rather than isolated unit tests.
- Exercises lang-item and minicore integration by embedding fixture snippets that require traits such as `Drop`, `Deref`, `Index`, `Iterator`, `Clone`, formatting, and panic support.
- Stdio assertions integrate with the interpreter's output capture path.
- Regression tests named after issue numbers document integration failures that previously crossed MIR, solver, and interpreter boundaries.

## Risks

- Tests depend on fixture minicore coverage; missing lang items can look like interpreter regressions.
- Host-call tests assume the interpreter's POSIX/syscall shims and target data layout match the fixture expectations.
- Many tests only assert absence of panic or a single output string, so subtle MIR shape regressions can pass unless they affect execution.
- The helper locates `main` by name in the final fixture file; malformed fixtures or duplicate definitions can obscure failures.
- Broad fixtures make failures high signal but sometimes difficult to localize without MIR pretty-print output.

## Test/Build Signals

- Running the crate's Rust test suite should execute every `#[test]` in this file.
- A passing `check_pass` means MIR lowering, monomorphization, and interpretation completed without `MirEvalError`.
- `check_pass_and_stdio` additionally verifies captured stdout/stderr.
- `check_panic` validates interpreter panic propagation and payload formatting.
- `check_error_with` is available for expected evaluator errors when a direct success or panic assertion is not sufficient.
