# Research: sources/rust/library/std/src/sys/thread_local/key/xous.rs

## Purpose
This file implements TLS key storage for Xous. Xous lacks native TLS destructors, so std allocates a per-thread TLS table, stores its pointer in the RISC-V `tp` register, and maintains a Rust-managed destructor list.

## Important APIs/Data Structures
`Key` is a `usize`, `Dtor` is an unsafe C ABI destructor, and `TLS_MEMORY_SIZE` is 4096 bytes. Global atomics `TLS_KEY_INDEX` and `DTORS` allocate keys and hold destructor nodes. `Node` stores a key, destructor, and linked-list next pointer.

## Control Flow
`tls_ptr_addr()` reads the `tp` register. `tls_table()` returns the existing table or maps a fresh writable page and installs it in `tp`. `create()` increments the global key counter and optionally registers a destructor. `set()` and `get()` index the current thread table. `destroy_tls()` runs destructors, then unmaps the table. `run_dtors()` performs up to five destructor passes and finally calls runtime cleanup.

## Dependencies
It depends on inline assembly, Xous memory mapping APIs (`map_memory`, `unmap_memory`, `MemoryFlags`), `System` allocator for destructor nodes, atomics, and `crate::rt::thread_cleanup`.

## Integration Points
`sys/thread_local/mod.rs` selects this backend for `target_os = "xous"` and exports `destroy_tls` for runtime cleanup. The racy `LazyKey` wraps `create` and `destroy`.

## Risks
Keys are bounded by the 4096-byte table and asserted to be between 1 and 1021. Keys are intentionally leaked. Assembly and pointer provenance around `tp` are platform-critical. Destructor nodes are process-long and not unregistered.

## Test/Build Signals
Shared key tests run under cfg where possible. The exported symbol names support tests that link to the production statics. Runtime confidence depends on Xous thread teardown calling `destroy_tls()`.
