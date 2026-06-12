# Research: sources/rust/src/tools/generate-windows-sys/src/main.rs

## Purpose

Regenerates Windows FFI bindings for `std` and appends ARM32 compatibility shims.

## Important APIs/Data Structures

`ARM32_SHIM` provides `WSADATA` and `CONTEXT` definitions for unsupported 32-bit ARM generation. `sort_bindings` preserves the header through `--filter`, sorts nonempty remaining lines case-insensitively, and rewrites the file.

## Control Flow

The tool takes the Rust repository path as argv[1], changes into `library/std/src/sys/pal/windows/c`, sorts `bindings.txt`, runs `windows_bindgen::bindgen(["--etc", "bindings.txt"])`, appends ARM shims to `windows_sys.rs`, and writes a tidy file-length ignore marker.

## Dependencies

Depends on `windows-bindgen`, filesystem read/write/seek APIs, and the standard library Windows C binding directory layout.

## Integration Points

Integrated into maintenance workflows for the checked-in generated `windows_sys.rs` file.

## Risks

The tool rewrites `bindings.txt` order and appends to `windows_sys.rs`, so repeated or failed runs can affect the working tree. It assumes argv[1] exists and binding generation succeeds.

## Test/Build Signals

Signals include a generated `windows_sys.rs`, sorted binding spec, and downstream std Windows target builds or tidy checks.
