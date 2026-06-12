# Research: sources/rust/src/tools/miri/src/shims/windows/handle.rs

## Purpose

This file defines Miri's structured representation of Windows `HANDLE` values and the conversions between those structured handles and scalar values visible to interpreted programs. It also implements core handle-related APIs such as `GetStdHandle`, `DuplicateHandle`, and `CloseHandle`.

## Important APIs/data structures

- `PseudoHandle` represents `CurrentThread` and `CurrentProcess`.
- `Handle` represents `Null`, `Pseudo`, `Thread(ThreadId)`, `File(FdNum)`, and `Invalid`.
- `HandleError` distinguishes structurally invalid handles from handles that structurally encode a thread id that does not exist.
- `Handle::to_scalar` packs a handle into a target-sized scalar, using sign-extended 32-bit handle behavior for 64-bit Windows.
- `Handle::try_from_scalar` unpacks and validates scalar handles, including thread lookup through the machine thread table.
- `EvalContextExt::read_handle` is the public read path used by shims. It aborts execution on invalid handles instead of letting individual shims silently accept them.
- `GetStdHandle`, `DuplicateHandle`, and `CloseHandle` implement selected Win32 handle APIs.

## Control flow

The encoding gives each handle variant a discriminant in the upper bits and variant data in the remaining bits. `Handle::Invalid` is deliberately assigned a discriminant/data pair that encodes to `u32::MAX`, matching `INVALID_HANDLE_VALUE`.

Scalar decoding first converts the target scalar to a sign-extended `isize`, requires it to fit in `i32`, unpacks discriminant and data, and then validates thread handles against the thread table. Terminated thread ids are still accepted, matching Windows handle lifetime semantics.

`GetStdHandle` maps Windows standard-handle constants to Miri's existing Unix-style descriptor numbers 0, 1, and 2, then returns encoded `Handle::File` values. `DuplicateHandle` only supports current-process-to-current-process duplication with `DUPLICATE_SAME_ACCESS`; file handles are cloned through the file descriptor table, while thread and pseudo handles are unsupported. `CloseHandle` detaches thread handles or removes file descriptors and closes their backing reference.

## Dependencies

The file depends on `rustc_abi::HasDataLayout` for target scalar encoding, `crate::shims::files::FdNum` for file handles, Miri thread identifiers, and the machine's file descriptor and thread registries.

It also uses `std::mem::variant_count` to compute discriminant packing width and Miri termination machinery for invalid-handle aborts.

## Integration points

All Windows shims that accept a HANDLE should use `read_handle`, giving the handle layer a single enforcement point. File-related APIs in `fs.rs`, thread APIs in `thread.rs`, and dispatch logic in `foreign_items.rs` all depend on this representation.

The encoding is intentionally Miri-internal and not a Windows ABI promise. Its only visible compatibility commitments are null, pseudo, thread/file identity within Miri, and `INVALID_HANDLE_VALUE`.

## Risks

The packed layout assumes the variant count remains small enough for the chosen invalid encoding. The code comments note that the invalid discriminant must be updated if the enum grows past the current constraints. File descriptor data is bit-preserving-cast between `u32` and `FdNum`, which assumes matching sizes.

The policy of aborting invalid handles is stricter than Windows in some cases. This is intentional, but programs that rely on Windows APIs returning errors for invalid handles may see Miri abort instead.

## Test/build signals

There is a unit test, `test_invalid_encoding`, asserting that `Handle::Invalid.to_packed()` equals `u32::MAX`. Other behavior is guarded through assertions in packing and runtime abort paths in `read_handle`. Build compatibility depends on `variant_count::<Handle>()` and the thread/file ID size assumptions remaining valid.
