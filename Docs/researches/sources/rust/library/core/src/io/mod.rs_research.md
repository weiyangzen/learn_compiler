# Research: sources/rust/library/core/src/io/mod.rs

## Purpose
This file is the public module facade for core I/O building blocks. It wires together borrowed-buffer support, cursor support, error kinds, and utility reader/writer adapter types without defining the heavier `std::io` traits in this file.

## Important APIs/data structures
The module declares private submodules `borrowed_buf`, `cursor`, `error`, and `util`. It re-exports `BorrowedBuf`, `BorrowedCursor`, `Cursor`, `ErrorKind`, `RawOsError`, utility types (`Chain`, `Empty`, `Repeat`, `Sink`, `Take`), public constructors (`empty`, `repeat`, `sink`), and hidden internal constructors (`chain`, `take`) for libstd.

## Control flow
There is no runtime control flow. The file is a compile-time namespace and stability-gate dispatcher that determines which internal items appear through `core::io`.

## Dependencies
It depends directly on the four sibling module files in `core/src/io`. All exported items carry unstable or hidden unstable feature attributes such as `core_io`, `core_io_borrowed_buf`, `raw_os_error_ty`, and `core_io_internals`.

## Integration points
This is the integration layer consumed by `std::io` and any code using unstable `core::io` APIs. The hidden `chain` and `take` constructors support trait method implementations outside this module while preserving public constructors and fields as controlled internals.

## Risks
The main risk is exposing the wrong stability level or leaking internals too broadly. Re-export omissions can make valid internal modules inaccessible, while accidental public exports can create compatibility obligations. The module boundary must stay aligned with the implementation files' feature gates.

## Test/build signals
Build signals are name-resolution and feature-gate tests for `core::io` exports. Rustdoc should show the intended public unstable items while hiding internal constructors unless requested. Downstream `std` builds exercise whether hidden internals remain available where required.
