# Research: sources/rust/src/tools/clippy/clippy_lints/src/utils/mod.rs

## Purpose
This module file exposes utility lint/developer submodules used by the Clippy lint crate.

## Important APIs/Data Structures
- Public submodules: `attr_collector`, `author`, `dump_hir`, and `format_args_collector`.

## Control Flow
There is no runtime control flow in this file. It declares module boundaries so other parts of `clippy_lints` can import the utility passes.

## Dependencies
The file depends only on Rust module resolution. Each child module carries its own rustc and Clippy dependencies.

## Integration Points
This module integrates the utility files into the crate's public module tree. Registration or use of the contained passes occurs elsewhere in the Clippy driver setup.

## Risks
Removing or renaming a `pub mod` entry breaks downstream imports and pass registration. Adding modules here exposes them to the crate API surface.

## Test/Build Signals
Build success is the main signal. Any missing child file or renamed module will fail compilation.
