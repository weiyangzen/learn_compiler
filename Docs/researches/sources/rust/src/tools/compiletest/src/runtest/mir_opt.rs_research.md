# Research: sources/rust/src/tools/compiletest/src/runtest/mir_opt.rs

## Purpose
This module runs MIR optimization tests. It compiles a source file with MIR dumping enabled, compares dumped MIR or MIR diffs against expected files, optionally blesses expected snapshots, and can verify the `.mir` output with FileCheck.

## Important APIs/Data Structures
- `TestCx::run_mir_opt_test` asks `miropt_test_tools` for expected dump files and pass filters.
- `check_mir_dump` compares every `MiroptTestFile`.
- `diff_mir_files` renders before/after MIR dumps into line-based diff text.
- `check_mir_test_timestamp` guards against stale output files older than the source.
- `MiroptTest`, `MiroptTestFile`, and `files_for_miropt_test` come from the `miropt_test_tools` crate.

## Control Flow
The runner parses MIR test metadata, extracts pass filters, compiles with `Emit::Mir`, and fails on compile error. During checking, bless mode removes old matching `.mir` and `.diff` files before writing new expected output. Non-bless mode requires expected files to exist and match normalized dumped output. If FileCheck is not skipped, the generated `.mir` file is checked too.

## Dependencies
The module depends on `std::fs`, `camino`, `glob`, `miropt_test_tools`, `tracing`, the shared `write_diff`, and central compile/output normalization helpers.

## Integration Points
It is dispatched by `TestMode::MirOpt`. `make_compile_args` adds MIR dump flags, optimization level, validation/linting, output directory, and optional unit-test pass enablement based on test props.

## Risks
- Stale MIR dump files can produce false passes, hence the timestamp check.
- Glob removal in bless mode must match the test crate/suffix correctly to avoid leaving obsolete snapshots.
- MIR output is highly sensitive to compiler implementation details, optimization passes, target panic strategy, and pointer width.

## Test/Build Signals
Passing tests compile successfully, produce all expected MIR dump files, match or bless expected snapshots, and pass FileCheck unless skipped. Failure output includes a focused textual diff.
