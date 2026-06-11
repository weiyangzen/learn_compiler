# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/atomic.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/atomic.h`
C/C++ compatibility shim for atomics in the public ABI. `PERFETTO_ATOMIC(TYPE)` maps to `std::atomic<T>` in C++ and `_Atomic(T)` in C, with load/store/memory-order macro aliases layered on top. This header underpins the ABI assumption later checked by `build.rs`; if compilers stop being layout-compatible here, the FFI becomes unsafe.
