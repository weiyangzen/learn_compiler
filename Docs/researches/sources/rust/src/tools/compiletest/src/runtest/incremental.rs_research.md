# Research: sources/rust/src/tools/compiletest/src/runtest/incremental.rs

## Purpose
This module implements per-revision incremental compilation tests. It interprets revision-name prefixes to decide whether each revision should check, build, fail, or run.

## Important APIs/Data Structures
- `IncrRevKind` is generated with `string_enum!` and maps prefixes `cpass`, `bfail`, `bpass`, and `rpass`.
- `IncrRevKind::for_revision_name` validates revision names and provides a generated error message listing allowed prefixes.
- `TestCx::run_incremental_test` compiles and optionally runs a single revision against a shared incremental directory.

## Control Flow
The runner requires an active revision and an already-created incremental directory. It maps the revision name to `IncrRevKind`, chooses `Emit::Metadata` for check-pass and full compile otherwise, chooses execution only for run-pass, and compiles. It then verifies compile status, checks structured diagnostics and pattern directives, and executes the produced binary for `rpass` revisions when running is enabled.

## Dependencies
It depends on `std::sync::LazyLock`, shared `Emit`, `TestCx`, `WillExecute`, and the `string_enum` macro from `util.rs`.

## Integration Points
`runtest.rs` initializes the shared incremental directory before looping revisions and ensures incremental mode runs serially. `make_compile_args` adds `-C incremental=...` and `-Zincremental-verify-ich`.

## Risks
- Revision names are part of the protocol; a typo produces a fatal setup error rather than a skipped test.
- All revisions share the same incremental directory, so setup/cleanup ordering matters.
- Output checks run per revision, so directives must be revision-filtered correctly in the source file.

## Test/Build Signals
Passing tests show expected compile/run status for every revision, valid diagnostic annotations, satisfied error patterns, and no forbidden output. Incremental cache correctness is indirectly signaled by successful repeated compilation with verification enabled.
