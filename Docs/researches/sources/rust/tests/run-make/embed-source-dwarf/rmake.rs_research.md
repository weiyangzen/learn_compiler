# Research: sources/rust/tests/run-make/embed-source-dwarf/rmake.rs

## Purpose
This is the run-make orchestration script for the `embed-source-dwarf` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the embed source dwarf scenario rather than defining the scenario payload itself. The file has 68 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use std::collections::HashMap;`; `use std::path::PathBuf;`; `use std::rc::Rc;`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include compares an observed value with an expected value; runs a produced binary.

## Dependencies
- Rust `use std::collections::HashMap`
- Rust `use std::path::PathBuf`
- Rust `use std::rc::Rc`
- Rust `use gimli::{EndianRcSlice, Reader, RunTimeEndian}`
- Rust `use object::{Object, ObjectSection}`
- Rust `use run_make_support::{gimli, object, rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `main.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
debug metadata checks can vary with platform defaults, debuginfo format, and optimization level. negative tests must distinguish the intended diagnostic from unrelated filesystem or loader failures.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: compares an observed value with an expected value; runs a produced binary.
