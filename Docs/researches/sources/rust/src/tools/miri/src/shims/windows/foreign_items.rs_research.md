# Research: sources/rust/src/tools/miri/src/shims/windows/foreign_items.rs

## Purpose

This file is the Windows foreign-item dispatcher for Miri. It maps imported Windows symbol names to Miri shim implementations, validates each ABI/signature, decodes operands, calls the appropriate Windows-specific helper, and writes return values back to the interpreter destination.

It also contains Windows path canonicalization support for `GetFullPathNameW`, including a Unix-host approximation of Win32 path normalization so Windows-target Miri executions can run on non-Windows hosts.

## Important APIs/data structures

- `is_dyn_sym(name: &str) -> bool` lists Windows APIs that std dynamically probes via `GetProcAddress`: `SetThreadDescription`, `GetThreadDescription`, `WaitOnAddress`, and `WakeByAddressSingle`.
- `win_get_full_path_name(path: &Path)` implements host-specific `GetFullPathNameW` behavior. On Windows it delegates to `path::absolute`; on Unix it normalizes separators, drive roots, UNC-like paths, `..`, trailing dots, and Windows magic device names.
- `EvalContextExt::emulate_foreign_item_inner` is the central dispatch hook. It matches `link_name.as_str()`, checks expected signatures with `check_shim_sig`, performs argument reads, and either writes a result or returns `NotSupported`.
- The dispatcher uses `Handle` and `PseudoHandle` from the Windows handle shim, `MiriMemoryKind::WinHeap` and `WinLocal` for allocation families, and many extension traits re-exported by `windows/mod.rs`.

## Control flow

The entry point obtains the mutable interpreter context and then branches by exact foreign symbol name. Each case follows a stable pattern: validate ABI, read or dereference arguments, call a lower-level shim if one exists, and write the result to `dest`.

Environment and process cases route to helpers such as `GetEnvironmentVariableW`, `SetCurrentDirectoryW`, `GetCurrentProcessId`, and `GetTempPathW`. File cases dispatch to `CreateFileW`, `NtReadFile`, `NtWriteFile`, `GetFileInformationByHandle`, `SetFileInformationByHandle`, `SetFilePointerEx`, `MoveFileExW`, `DeleteFileW`, and handle helpers. Heap APIs allocate, reallocate, or free Miri allocations in Windows heap/local memory kinds.

Synchronization and thread cases bridge to `InitOnceBeginInitialize`, `WaitOnAddress`, wake functions, `CreateThread`, `WaitForSingleObject`, pseudo-handle constructors, thread-description helpers, and thread-id queries. Randomness cases call `gen_random` for `SystemFunction036`, `ProcessPrng`, and `BCryptGenRandom`, with explicit flag validation.

Fallback behavior is deliberate. Some APIs are std-only stubs gated by `frame_in_std()`, some unsupported combinations throw `throw_unsup_format!`, and unknown symbols return `EmulateItemResult::NotSupported`.

## Dependencies

This file depends on Rust compiler internals (`rustc_abi`, `rustc_middle`, `rustc_span`, `rustc_target`) for ABI validation and target metadata. It relies on Miri-wide primitives from `crate::*`, Windows helpers from `crate::shims::windows::*`, OS string conversion, unwind handling, time/random/TLS support, and file/handle/thread/sync shims.

Host filesystem and path APIs are used for path resolution and module filename emulation. The Unix implementation of `win_get_full_path_name` uses `LazyLock` and `FxHashSet` for magic filename recognition.

## Integration points

The dispatcher is called by Miri's general foreign-item emulation layer after the `shims/windows` module has been selected for a Windows target. It integrates imported Windows APIs with the rest of the interpreter by using shared `MiriInterpCx` methods for memory, scheduling, TLS, filesystem descriptors, random bytes, and unwinding.

It is also the dynamic-symbol bridge for Windows std: `GetProcAddress` returns `DynSym` function pointers only for the set recognized by `is_dyn_sym`. HANDLE values produced or consumed here must round-trip through `handle.rs`.

## Risks

The file intentionally implements only the subset of Win32/NT APIs needed by Rust std and common crates. Unsupported flags, non-null callback pointers, security attributes, APC parameters, waitable timers, and many std-only console calls are either rejected or stubbed.

The Unix-host `GetFullPathNameW` approximation is explicitly incomplete for corner cases in Windows path syntax. Several file operations use host APIs and can race with filesystem changes. Some behavior is host-shaped, such as `current_exe` for `GetModuleFileNameW` and Unix short reads/writes leaking through `NtReadFile`/`NtWriteFile`.

## Test/build signals

The file contains many `FIXME: This does not have a direct test (#3179)` comments, indicating broad shim coverage is not directly tested. Signature validation through `check_shim_sig`, target checks, isolation checks, and explicit unsupported errors are the primary runtime guards. Successful build depends on all called extension traits being in scope through `windows/mod.rs` and `crate::*`.
