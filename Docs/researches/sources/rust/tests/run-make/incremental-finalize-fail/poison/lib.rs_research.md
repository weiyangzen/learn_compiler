# Research: sources/rust/tests/run-make/incremental-finalize-fail/poison/lib.rs

## Purpose
This Rust crate fixture belongs to the `poison` run-make test and supplies Rust code used to exercise the poison behavior under the local rmake script. The file has 87 lines and touches incremental compilation state, touches dependency-file output. Initial content cues: `extern crate proc_macro;`; `use std::fs;`; `use std::path::PathBuf;`

## Important APIs/Data Structures
- function `poison_finalize`
- function `poison_unix`
- function `poison_windows`
- function `find_crate_dir`
- function `find_working_dir`
- extern crate `proc_macro`

## Control Flow
Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- Rust `use std::fs`
- Rust `use std::path::PathBuf`
- Rust `use proc_macro::TokenStream`
- Rust `use std::os::unix::fs::PermissionsExt`
- Rust extern crate `proc_macro`
- run-make helper/tool `rustc`

## Integration Points
No other listed files share this directory in this work item. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. incremental compilation tests depend on stable cache paths, file timestamps, and dependency graph invalidation. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
