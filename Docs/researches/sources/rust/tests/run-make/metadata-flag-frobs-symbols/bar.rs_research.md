# Research: sources/rust/tests/run-make/metadata-flag-frobs-symbols/bar.rs

## Purpose
This Rust binary entry point belongs to the `metadata-flag-frobs-symbols` run-make test and supplies Rust code used to exercise the metadata flag frobs symbols behavior under the local rmake script. The file has 8 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate foo1;`; `extern crate foo2;`; `fn main() {`

## Important APIs/Data Structures
- function `main`
- extern crate `foo1`
- extern crate `foo2`

## Control Flow
When compiled as a binary, execution starts at `main`. Runtime behavior is checked through panics/assertions embedded in the fixture.

## Dependencies
- Rust extern crate `foo1`
- Rust extern crate `foo2`

## Integration Points
Listed sibling integration files: `foo.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The file contains runtime assertions or deliberate failure points; a successful run means those checks matched the expected path under rmake.
