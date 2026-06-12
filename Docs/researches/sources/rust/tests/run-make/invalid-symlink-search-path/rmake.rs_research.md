# Research: sources/rust/tests/run-make/invalid-symlink-search-path/rmake.rs

## Purpose
This is the run-make orchestration script for the `invalid-symlink-search-path` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the invalid symlink search path scenario rather than defining the scenario payload itself. The file has 35 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{path, rfs, rustc};`; `fn main() {`; `rfs::create_dir("out");`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stderr does not contain a forbidden fragment; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{path, rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
No other listed files share this directory in this work item. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. negative tests must distinguish the intended diagnostic from unrelated filesystem or loader failures. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct. diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stderr does not contain a forbidden fragment; contains explicit checking logic; runs a produced binary.
