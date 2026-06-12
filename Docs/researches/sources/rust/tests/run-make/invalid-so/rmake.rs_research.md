# Research: sources/rust/tests/run-make/invalid-so/rmake.rs

## Purpose
This is the run-make orchestration script for the `invalid-so` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the invalid so scenario rather than defining the scenario payload itself. The file has 21 lines and participates in dynamic-library output. Initial content cues: `use run_make_support::{dynamic_lib_name, rfs, rustc};`; `fn main() {`; `rfs::create_file(dynamic_lib_name("foo"));`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run_fail`, `run_make_support`, `target`, `dynamic_lib_name` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stderr text; contains explicit checking logic.

## Dependencies
- Rust `use run_make_support::{dynamic_lib_name, rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`
- run-make helper/tool `dynamic_lib_name`

## Integration Points
Listed sibling integration files: `bar.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. negative tests must distinguish the intended diagnostic from unrelated filesystem or loader failures. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stderr text; contains explicit checking logic.
