# Research: sources/rust/src/tools/compiletest/src/lib.rs

## Purpose

`lib.rs` is the compiletest library root. It declares modules, parses CLI configuration, performs process-level setup, discovers tests, applies directive-based collection decisions, performs up-to-date checks, and delegates execution to the local executor.

## Important APIs and Data Structures

- `parse_config()` builds `Config` from getopts arguments and environment-derived data.
- `run_tests()` installs global setup, discovers debugger configs, collects tests, and exits on failure.
- `TestCollectorCx` holds read-only collection context: config, directive cache, common input stamp, and modified tests.
- `TestCollector` accumulates `CollectedTest` values, path stems, and directive poison state.
- `Stamp` tracks maximum modification time for up-to-date checks.
- Collection helpers include `collect_and_make_tests()`, `collect_tests_from_dir()`, `make_test()`, `files_related_to_test()`, `is_up_to_date()`, and `make_test_name_and_filterable_path()`.

## Control Flow

After config parsing, `run_tests()` installs the panic hook, removes rustfix coverage output if needed, raises file descriptor limits, sets Windows compatibility environment, expands debugger configs for debuginfo mode, collects all tests, sorts them, and calls `executor::run_tests()`.

Collection recursively scans the suite, skips ignored directories and nonmatching backend-specific directories, treats run-make directories with `rmake.rs` as tests, parses directives, validates names, determines revisions, builds a `CollectedTestDesc`, applies up-to-date skipping, and creates one `CollectedTest` per revision except incremental mode.

## Dependencies

The file depends on nearly every compiletest subsystem: `common`, `debuggers`, `directives`, `edition`, `executor`, `raise_fd_limit`, `runtest`, `util`, `walkdir`, `rayon`, `getopts`, `camino`, build-helper git queries, filesystem/environment APIs, and tracing.

## Integration Points

The compiletest binary calls into this library. Bootstrap supplies CLI arguments and consumes executor JSON. Runtest modules consume `Config`, `TestPaths`, and `TestProps` created from directives.

## Risks

The CLI surface is large and many options are required. Test discovery still walks whole suites before filtering. Up-to-date checks are timestamp and config-hash based and can miss transitive auxiliaries. Collection is parallel for directory entries, so shared accumulation must stay merge-only. Overlapping test stems are forbidden to avoid output directory collisions.

## Test and Build Signals

Signals include successful bootstrap invocation with required options, correct test collection for UI/run-make/debugger modes, no overlapping-path panics, correct `--only-modified` behavior, valid up-to-date skipping, and executor success status matching suite results.
