# Research: sources/rust/src/tools/miri/src/shims/backtrace.rs

## Purpose

`shims/backtrace.rs` implements Miri's internal backtrace intrinsics. It lets interpreted code query stack depth, collect opaque frame pointers, resolve a frame pointer to metadata, and copy resolved function/file names into user-provided buffers.

## Important APIs/Data Structures

- `handle_miri_backtrace_size` returns the active thread stack length.
- `handle_miri_get_backtrace` writes opaque frame pointers into a caller-provided buffer.
- `resolve_frame_pointer` decodes an opaque frame pointer into `Instance`, source location, function name, and filename.
- `handle_miri_resolve_frame` writes line, column, name length, filename length, and optionally the function pointer into a repr(C) result struct.
- `handle_miri_resolve_frame_names` copies name and filename bytes into caller buffers.

## Control Flow

Backtrace collection walks the active stack from newest to oldest, collapses hygiene spans similarly to debuginfo, and encodes each frame as a function pointer plus an offset equal to `span.lo`. Resolution reverses this by extracting the allocation ID and offset from the pointer, requiring that the allocation be a global function allocation, looking up the source-map character position, and deriving strings from the function instance and remapped filename.

The public handlers validate shim signatures and flags. Older v0 flags are rejected as unsupported. `handle_miri_resolve_frame` validates that the result struct has four or five fields and uses `#[repr(C)]`, then writes lengths, line/column, and optional function pointer.

## Dependencies

The file depends on rustc ABI metadata, source-map location types, hygiene span collapsing, `Instance`, interpreter stack/frame APIs, function-pointer allocation APIs, pointer reads/writes, field projection, and `ToU64` from helpers.

## Integration Points

The foreign-item shim layer calls these handlers for Miri-specific backtrace symbols. The opaque frame representation uses the same function-pointer/provenance machinery as normal interpreter function pointers. Diagnostics and std backtrace support can consume this data from interpreted code.

## Risks

Frame pointers are intentionally opaque and not real readable memory; user code must only pass them back to Miri's resolver. Encoding source byte positions in pointer offsets depends on offsets fitting in the target pointer representation and being recoverable as `BytePos`. Struct shape and flags are part of an ABI contract; mismatches are UB or unsupported. The deprecated four-field result remains temporarily supported.

## Test/Build Signals

Tests should cover stack-size reporting, frame order, v1 get/resolve flows, name buffer copying, repr(C) validation, bad struct field counts, unsupported flag values, and behavior with inlined/collapsed spans and remapped paths.
