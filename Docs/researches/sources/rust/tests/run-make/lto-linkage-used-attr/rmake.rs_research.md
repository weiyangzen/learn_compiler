# Research: sources/rust/tests/run-make/lto-linkage-used-attr/rmake.rs

## Purpose
This is the run-make orchestration script for the `lto-linkage-used-attr` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the lto linkage used attr scenario rather than defining the scenario payload itself. The file has 15 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::rustc;`; `fn main() {`; `rustc().arg("-Cdebuginfo=0").opt_level("3").input("lib.rs").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support` to build, run, and inspect artifacts. Observed outcomes include contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::rustc`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`

## Integration Points
Listed sibling integration files: `lib.rs`, `main.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. debug metadata checks can vary with platform defaults, debuginfo format, and optimization level. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: contains explicit checking logic; runs a produced binary.
