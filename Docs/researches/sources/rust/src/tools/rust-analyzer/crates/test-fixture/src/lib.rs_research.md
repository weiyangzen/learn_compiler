# Research: sources/rust/src/tools/rust-analyzer/crates/test-fixture/src/lib.rs

## Purpose
Turns annotated fixture strings into rust-analyzer test databases, crate graphs, source roots, proc macro definitions, minicore setup, cursor positions, and file ranges.

## Important APIs/data structures
`WithFixture` provides `with_single_file`, `with_many_files`, `with_files`, `with_files_extra_proc_macros`, `with_position`, `with_range`, `with_range_or_offset`, and `test_crate`. `ChangeFixture` stores file positions, file lines, editioned files, a `ChangeWithProcMacros`, and sysroot files. `WORKSPACE` identifies source root zero.

## Control flow
Trait helpers create a default database, parse fixtures into `ChangeFixture`, apply the change, and return requested file/position data. `parse_with_proc_macros` walks fixture entries, extracts `$0`, builds file changes, creates crate graph entries/dependencies, manages source-root transitions, and prepares proc macro/test environment state.

## Dependencies
Depends on `base_db`, `cfg`, `hir_expand`, `intern`, `paths`, `span`, `stdx`, `test_utils`, `triomphe`, and standard synchronization/memory utilities.

## Integration points
Bridges `test-utils::Fixture` parsing to the salsa/database layer used by rust-analyzer tests.

## Risks
Many validations are assert-based. Malformed metadata panics early. Only one file position is supported per fixture, and crate/source-root semantics must mirror real project loading.

## Test/build signals
Exercised indirectly by downstream tests using `WithFixture`; `in-rust-tree` gates rustc-private compatibility.
