# Research: sources/rust/library/std/src/sys/args/sgx.rs

## Purpose
Stores and exposes Fortanix SGX command-line arguments copied from enclave usercall buffers during runtime initialization.

## Important APIs/Data Structures
Defines static atomic `ARGS`, `ArgsStore = Vec<OsString>`, unsafe `init(argc, argv)`, custom `Args` over `slice::Iter<'static, OsString>`, and iterator trait implementations that clone items.

## Control Flow
`init` converts raw user buffers into owned `OsString`s and stores a boxed vector pointer in `ARGS`. `args` loads that pointer, falls back to an empty slice if absent, and returns an iterator that clones values on demand.

## Dependencies
Depends on SGX usercall allocation buffers, `AtomicUsize`, `Ordering::Relaxed`, `FromInner`, `Buf`, `OsString`, and iterator traits.

## Integration Points
Selected by `args/mod.rs` for Fortanix SGX. The exported symbol name keeps a single static instance shared with std unit tests.

## Risks
The module uses integer/pointer casts and relaxed atomics, relying on one-time initialization. The boxed args store is intentionally leaked for static lifetime. Multiple init calls could overwrite the pointer.

## Test/Build Signals
Build signals include `fuzzy_provenance_casts` allowance and export-name attributes. Tests should cover no-init empty args, init conversion, double-ended iteration, and exact-size behavior.
