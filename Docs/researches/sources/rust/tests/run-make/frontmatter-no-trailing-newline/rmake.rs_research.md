# Research: sources/rust/tests/run-make/frontmatter-no-trailing-newline/rmake.rs

## Purpose
This is the run-make orchestration script for the `frontmatter-no-trailing-newline` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the frontmatter no trailing newline scenario rather than defining the scenario payload itself. The file has 19 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{rfs, rustc};`; `fn main() {`; `rfs::write("test.rs", b"----");`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run_fail`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stderr text; checks stderr does not contain a forbidden fragment.

## Dependencies
- Rust `use run_make_support::{rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
No other listed files share this directory in this work item. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
negative tests must distinguish the intended diagnostic from unrelated filesystem or loader failures. diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stderr text; checks stderr does not contain a forbidden fragment.
