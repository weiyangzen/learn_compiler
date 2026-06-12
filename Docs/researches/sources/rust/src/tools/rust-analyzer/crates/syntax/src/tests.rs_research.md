# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/tests.rs

## Purpose
Integration tests for syntax parsing, validation fixtures, parser fuzz failures, reparse fuzz failures, benchmark parsing, and self-hosting parse coverage.

## Important APIs/data structures
Tests include `parse_smoke_test`, `benchmark_parser`, `validation_tests`, `parser_fuzz_tests`, `reparse_fuzz_tests`, and `self_hosting_parsing`. Helpers include `dir_tests`, `collect_rust_files`, `rust_files_in_dir`, `read_text`, and `assert_errors_are_present`.

## Control flow
Validation fixtures are parsed, required to produce errors, and compared to `.rast` expect files. Parser fuzz fixtures run through `fuzz::check_parser`. Reparse fixtures become `fuzz::CheckReparse` cases. Self-hosting walks rust-analyzer crates, excludes syntax test data, and parses files in parallel.

## Dependencies
Uses filesystem APIs, `expect_test`, `parser::Edition`, `rayon`, `stdx`, `test_utils`, local `SourceFile`, `SyntaxError`, AST APIs, and `fuzz`.

## Integration points
Binds `crates/syntax/test_data` to parser and validation behavior. Benchmark parsing uses `test_utils::bench_fixture::glorious_old_parser`.

## Risks
Assumes rust-analyzer workspace layout through `project_root()/crates/syntax/test_data`. Self-hosting asserts more than 100 files and is path-sensitive.

## Test/build signals
`RUN_SLOW_BENCHES` enables benchmark timing. Expect files are generated when missing but tests fail until accepted.
