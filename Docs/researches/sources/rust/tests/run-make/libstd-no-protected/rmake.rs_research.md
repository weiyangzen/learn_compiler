# Research: sources/rust/tests/run-make/libstd-no-protected/rmake.rs

## Purpose
This is the run-make orchestration script for the `libstd-no-protected` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the libstd no protected scenario rather than defining the scenario payload itself. The file has 61 lines and touches dependency-file output. Initial content cues: `use run_make_support::object::Endianness;`; `use run_make_support::object::read::archive::ArchiveFile;`; `use run_make_support::object::read::elf::{FileHeader as _, SectionHeader as _};`

## Important APIs/Data Structures
- function `main`
- type `FileHeader`
- type `SymbolTable`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include compares an observed value with an expected value; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::object::Endianness`
- Rust `use run_make_support::object::read::archive::ArchiveFile`
- Rust `use run_make_support::object::read::elf::{FileHeader as _, SectionHeader as _}`
- Rust `use run_make_support::rfs::read`
- Rust `use run_make_support::{has_prefix, has_suffix, object, path, rustc, shallow_find_files, target}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
No other listed files share this directory in this work item. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: compares an observed value with an expected value; contains explicit checking logic; runs a produced binary.
