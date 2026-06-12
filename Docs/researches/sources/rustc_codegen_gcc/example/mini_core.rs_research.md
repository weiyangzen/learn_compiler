# Research: sources/rustc_codegen_gcc/example/mini_core.rs

## Purpose
This file provides a minimal no-core replacement for enough of `core`, `alloc`, and runtime lang items to compile no-core backend examples.

## Important APIs/Data Structures
It defines lang items and traits including `Pointee`, `Sized`, `Copy`, `Sync`, `Freeze`, `StructuralPartialEq`, arithmetic traits, `PartialEq`, `FnOnce`, `FnMut`, panic lang items, `Deref`, `Drop`, `Unpin`, `CoerceUnsized`, `DispatchFromDyn`, `LegacyReceiver`, `Receiver`, `PanicLocation`, `Index`, `VaList`, and allocator markers. It also defines `NonNull`, `Unique`, `Box`, `MaybeUninit`, `ManuallyDrop`, intrinsic declarations, libc declarations, builtin macros, and `get_tls`.

## Control Flow
Most items are definitions used by the compiler during type checking and codegen. Runtime paths include panic functions printing to libc and aborting, `Box::new` allocating with `malloc` and copying bytes, `Drop for Box` freeing memory, index implementations, and `get_tls` reading a thread-local static.

## Dependencies
It depends on many unstable lang-item/internal features, compiler built-in macros, rustc intrinsics, and C functions such as `puts`, `printf`, `malloc`, `free`, and memory routines.

## Integration Points
`example.rs` and `mini_core_hello_world.rs` import this crate. `test.rs` compiles it first in `mini_tests` as `mini_core`, producing the minimal support library for no-core regression tests.

## Risks
This is intentionally incomplete and can diverge from real core semantics. Unsafe `Box` allocation/copy/drop routines do not fully model ownership, initialization, or allocator behavior. Lang-item requirements change frequently on nightly rustc, so this file is sensitive to compiler version changes.

## Test/Build Signals
Successful compilation of `mini_core`, `example`, and execution of `mini_core_hello_world` are the main signals. Errors usually reveal new required lang items, changed intrinsic signatures, or backend issues with no-core lowering.
