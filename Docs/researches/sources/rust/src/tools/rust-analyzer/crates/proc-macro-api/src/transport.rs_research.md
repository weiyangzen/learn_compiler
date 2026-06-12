# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-api/src/transport.rs

## Purpose

Declares the transport submodules used by proc-macro API message codecs.

## Important APIs and Data Structures

The file exposes `json` and `postcard` as crate-private modules. There are no runtime data structures or functions in this module itself.

## Control Flow

Control flow is purely module resolution: protocol code imports `transport::json` or `transport::postcard` and then calls the concrete read/write/encode/decode helpers defined there.

## Dependencies

Depends only on adjacent source files `transport/json.rs` and `transport/postcard.rs`.

## Integration Points

This is the namespace boundary between protocol message schemas and wire-format implementations. Legacy JSON and bidirectional postcard code rely on it to keep framing choices separate from request/response types.

## Risks

The main risk is accidental visibility or module renaming that breaks internal protocol imports. Because it is crate-private, external consumers should not depend on this path directly.

## Test and Build Signals

Build coverage is compilation of proc-macro-api and any tests importing legacy or bidirectional messages. There is no standalone runtime test for this file.
