# Research: sources/rust/src/tools/html-checker/Cargo.toml

## Purpose

Declares the `html-checker` binary package for validating generated Rust documentation HTML with HTML Tidy.

## Important APIs/Data Structures

The manifest sets edition 2021, a binary named `html-checker` at `main.rs`, and dependencies on `walkdir` and `rayon`.

## Control Flow

Cargo compiles the standalone root `main.rs` binary that walks documentation trees and invokes the external `tidy` command.

## Dependencies

Depends on external HTML Tidy at runtime plus Rust crates for parallel directory traversal.

## Integration Points

Used by documentation CI or bootstrap checks over generated doc folders.

## Risks

The manifest cannot guarantee the required `tidy` binary version; that is handled partially at runtime on macOS.

## Test/Build Signals

Build signals are cargo compilation; runtime signals are tidy invocation success and zero reported HTML errors.
