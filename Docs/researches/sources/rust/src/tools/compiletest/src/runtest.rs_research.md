# Research: sources/rust/src/tools/compiletest/src/runtest.rs

## Purpose
This is the core compiletest execution engine. It converts parsed test directives and global configuration into per-test command lines, dispatches to suite-specific runners, builds auxiliary crates, captures subprocess output, normalizes diagnostics, compares against expected files, blesses outputs, and reports failures.

## Important APIs/Data Structures
- `run(config, stdout, stderr, testpaths, revision)` is the public entry point for one test file/revision.
- `compute_stamp_hash` records inputs that affect rerun decisions, including stage, runner, edition, debugger paths, and selected UI pass override.
- `TestCx<'test>` is the central context holding `Config`, `TestProps`, `TestPaths`, output handles, and the optional revision.
- `ReadFrom`, `TestOutput`, `WillExecute`, `Emit`, and `CompilerKind` parameterize compile, pretty-print, run, and rustdoc flows.
- `ProcRes` stores exit status, stdout, stderr, truncation state, and printable command line.
- `TargetLocation`, `AllowUnused`, `LinkToAux`, `AuxType`, `CompareOutcome`, and `DocKind` describe command-construction and comparison decisions.

## Control Flow
`run` validates target/debugger prerequisites, loads `TestProps`, prepares output directories, initializes incremental state, and then calls `run_revision` once or per incremental revision. `run_revision` dispatches by `TestMode` into modules such as `ui`, `run_make`, `mir_opt`, `coverage`, `debuginfo`, and `rustdoc_json`.

The shared compile path is `compile_test` -> `compile_test_general` -> `make_compile_args` -> `compose_and_run_compiler` -> `compose_and_run`. `make_compile_args` injects sysroot, target, check-cfg revision flags, mode-specific rustc flags, compare-mode flags, warning allowances, aux search paths, linker settings, and test-provided compile flags. `compose_and_run` adds dynamic-library paths, spawns the process with stdout/stderr/stdin piped, writes optional stdin, reads both streams through `read2_abbreviated`, and emits `.out`/`.err` side files.

Expected-output flows normalize stdout/stderr, choose revision/compare-mode paths, compare by full text, sorted lines, or runner-subset semantics, optionally bless expected files, and print diffs. Diagnostic flows parse JSON output, match `//~` annotations, enforce `error-pattern` and `forbid-output`, and emit suggestions for near misses.

## Dependencies
This file depends heavily on compiletest internal modules: `common`, `directives`, `errors`, `json`, `output_capture`, `read2`, `util`, and `stamp_file_path`. External crates include `build_helper`, `camino`, `colored`, `regex`, `tracing`, `anstyle_svg`, `home`, `indexmap`, and `diff` through helper modules.

## Integration Points
Suite-specific files are private modules that extend `TestCx` with mode runners. The core also integrates with rustc/rustdoc binaries, FileCheck, debugger tooling, remote-test-client, Android adb/gdbserver, platform dynamic-library paths, rustfix output, and expected-output files such as `.stderr`, `.stdout`, `.fixed`, `.coverage`, `.mir`, and compare-mode variants.

## Risks
- Command-line construction is highly order-sensitive; defaults must appear before test flags where overrides are intended.
- Normalization has many platform, JSON, path, and symbol-mangling heuristics. Small changes can cause broad blessing churn.
- Aux crate handling mixes host/target/proc-macro/dylib/static decisions and is sensitive to targets such as musl, wasm, bpf, VxWorks, and coverage.
- `split_maybe_args` splits runner strings on spaces only, so quoted runner arguments are not modeled.
- Failure reporting uses panics/resume-unwind by design; callers must preserve detailed `ProcRes` output before unwinding.

## Test/Build Signals
Signals come from compiletest's own unit tests in `runtest/tests.rs`, from the entire Rust test suite modes that exercise this engine, and from stamp-file behavior. Important build signals include successful rustc/rustdoc invocation, matching expected-output files, non-truncated comparable output, valid JSON diagnostics, successful FileCheck runs, and stable normalized diffs.
