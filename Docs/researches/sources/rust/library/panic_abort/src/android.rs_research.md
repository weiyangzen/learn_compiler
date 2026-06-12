# Research: sources/rust/library/panic_abort/src/android.rs

## Purpose

`android.rs` attaches Rust panic messages to Android process aborts by weakly resolving and calling libc's `android_set_abort_message` when available.

## Important APIs and Data Structures

- `ANDROID_SET_ABORT_MESSAGE` stores the null-terminated symbol name for `dlsym`.
- `SetAbortMessageType` is the C ABI function pointer type accepting a C string.
- `android_set_abort_message` accepts `&mut dyn PanicPayload`, extracts `&'static str` or `String`, and forwards bytes to Android.
- `libc::dlsym`, `libc::malloc`, `copy_nonoverlapping`, and `transmute` bridge Rust panic data to the C abort-message API.

## Control Flow

The function resolves `android_set_abort_message` from `RTLD_DEFAULT`. If the symbol is missing, the payload is not a string, the message is empty, or allocation fails, it returns without changing abort behavior. Otherwise it allocates a null-terminated buffer, copies the message bytes, casts the resolved address to the expected function pointer, and calls it.

## Dependencies

The file depends on `alloc::string::String`, `core::panic::PanicPayload`, low-level memory operations from `core`, and Android `libc` dynamic loading/allocation APIs.

## Integration Points

`panic_abort::src/lib.rs` calls this function from `__rust_start_panic` under `cfg(target_os = "android")` before invoking `__rust_abort`. It enriches native crash reports without changing the abort-only panic runtime contract.

## Risks

This code runs during panic and possibly after allocation failure, so allocation and symbol lookup must fail gracefully. The transmuted function pointer depends on the exact C ABI. The allocated message buffer is intentionally not reclaimed before abort, which is acceptable only because the process is terminating.

## Test and Build Signals

Android target builds should compile this file only when `libc` and `alloc` are present. Runtime crash diagnostics on API levels with `android_set_abort_message` should include string panic messages; older or symbol-missing systems should still abort normally.
