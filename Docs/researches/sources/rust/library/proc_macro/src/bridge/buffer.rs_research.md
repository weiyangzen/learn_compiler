# Research: sources/rust/library/proc_macro/src/bridge/buffer.rs

## Purpose
Defines the FFI-stable buffer used for same-process proc_macro client/server RPC communication.

## Important APIs/Data Structures
`#[repr(C)] pub struct Buffer` stores raw data pointer, length, capacity, and function pointers for reserve and drop. It implements `Default`, `Deref<[u8]>`, `DerefMut`, `Write`, `Drop`, and `From<Vec<u8>>`. Methods include `new`, `clear`, `take`, `extend_from_array`, `extend_from_slice`, and `push`.

## Control Flow
Buffers originate from `Vec<u8>` and carry reserve/drop callbacks from the creating proc_macro instance. Writers append bytes, invoking the callback when capacity is insufficient. `take` swaps out a buffer, and `Drop` converts the raw parts back to a `Vec` through the stored callback.

## Dependencies
Depends on raw vector parts, `ManuallyDrop`, function pointers with `extern "C"`, slice conversion, and `std::io::Write`.

## Integration Points
Used by `rpc.rs`, `client.rs`, `server.rs`, and `closure.rs` as the serialized message container crossing the proc_macro bridge boundary.

## Risks
The function pointers are only safe for buffers created by the same proc_macro implementation. Incorrect ownership, double-drop, or mismatched callbacks can corrupt memory. The unsafe `Send`/`Sync` impls rely on the buffer being treated as owned bytes during transfer.

## Test/Build Signals
Indirect signals come from proc_macro execution and RPC round-trips. Serialization failures, crashes, or allocator issues during macro expansion can implicate this buffer layer.
