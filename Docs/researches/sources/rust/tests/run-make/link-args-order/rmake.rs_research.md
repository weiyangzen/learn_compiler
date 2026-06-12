# Research: sources/rust/tests/run-make/link-args-order/rmake.rs

## Purpose
This is the run-make orchestration script for the `link-args-order` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the link args order scenario rather than defining the scenario payload itself. The file has 34 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{is_windows_msvc, rustc};`; `fn main() {`; `let linker = if is_windows_msvc() { "msvc" } else { "ld" };`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run_fail`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stdout text; contains explicit checking logic.

## Dependencies
- Rust `use run_make_support::{is_windows_msvc, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `empty.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stdout text; contains explicit checking logic.
