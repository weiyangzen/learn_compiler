# Research: sources/rust/tests/run-make/invalid-library/rmake.rs

## Purpose
This is the run-make orchestration script for the `invalid-library` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the invalid library scenario rather than defining the scenario payload itself. The file has 13 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{llvm_ar, rfs, rustc};`; `fn main() {`; `rfs::create_file("lib.rmeta");`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `llvm_ar` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; checks stderr text; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{llvm_ar, rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `llvm_ar`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
negative tests must distinguish the intended diagnostic from unrelated filesystem or loader failures. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct. diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; checks stderr text; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.
