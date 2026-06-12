# Research: sources/sparse/validation/test-suite

## Purpose

`test-suite` is the shell harness that executes Sparse validation fixtures and compares their actual output with embedded `check-*` expectations.

## Important APIs and Data Structures

Important APIs are shell functions `get_tag_value`, `has_patterns`, `has_each_patterns`, `has_none_patterns`, `minmax_patterns`, `match_patterns`, `return_patterns`, `do_test`, `do_test_suite`, and `do_format`. State variables track default commands, disabled commands, verbosity, abort behavior, and pass/fail/known-failure counts.

## Control Flow

The script changes to the validation directory, discovers tests or accepts explicit files/directories, parses tags from comments, skips unavailable tools or incompatible architectures, runs the requested Sparse command under an optional timeout, diffs expected stderr/stdout blocks, checks pattern assertions, accounts for known failures, removes temporary files on pass, and exits with aggregate status.

## Dependencies

It depends on `/bin/sh`, `grep`, `sed`, `diff`, `find`, `sort`, `timeout` when requested, the sibling Sparse binaries under `..`, and environment variables such as `SPARSE_TEST_ARGS`, `SPARSE_TEST_FLAGS`, and `V`.

## Integration Points

Every listed Sparse validation fixture integrates through this harness. The `format` mode also helps authors append correctly shaped `check-*` blocks to new fixtures.

## Risks

Risks include fragile shell quoting around `check-command`, stale line-number expectations, temporary `*.got`/`*.diff` files after failures, and false skips when helper binaries such as `sparse-llvm` or `scheck` are not built.

## Test and Build Signals

Useful signals are `sources/sparse/validation/test-suite single <file>`, running the harness over a subset directory, verifying known failures are reported as XFAIL rather than XPASS, and confirming final `OK/KO` aggregate counts.
