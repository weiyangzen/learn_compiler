# Research: sources/rust/tests/run-make/error-writing-dependencies/rmake.rs

## Purpose
This is the run-make orchestration script for the `error-writing-dependencies` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the error writing dependencies scenario rather than defining the scenario payload itself. The file has 17 lines and touches dependency-file output. Initial content cues: `use run_make_support::rustc;`; `fn main() {`; `let out = rustc().input("foo.rs").emit("dep-info").out_dir("foo/bar/baz").run_fail();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run_fail`, `run_make_support` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stderr text; contains explicit checking logic.

## Dependencies
- Rust `use run_make_support::rustc`
- run-make helper/tool `rustc`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
dependency output is path-sensitive, especially with escaped spaces, generated files, and error paths. negative tests must distinguish the intended diagnostic from unrelated filesystem or loader failures. emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling. diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stderr text; contains explicit checking logic.
