# Research: sources/rust/tests/incremental/issue-108481-feed-eval-always.rs

## Purpose
MCVE kindly provided by Nilstrieb at https://github.com/rust-lang/rust/issues/108481#issuecomment-1493080185

## Important APIs/Data Structures
- `struct ConstGeneric`
- `impl ConstGeneric<CHUNK_SIZE>`

## Control Flow
- `cfg` appears 1 time
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- `use std::fmt::Debug`
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `revisions: bpass1 bpass2`; `ignore-backends: gcc`.

## Risks
- The fixture is compact, so simplifying names, cfgs, or type relationships can erase the original regression shape.

## Test/Build Signals
- directive `revisions: bpass1 bpass2`
- directive `ignore-backends: gcc`

