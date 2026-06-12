# Research: sources/llvm-project/openmp/runtime/src/thirdparty/ittnotify/legacy/ittnotify.h

## Purpose

This header exposes the legacy ITT Notify user API and compatibility macros. It provides platform selection, calling conventions, versioned function-pointer naming, and public legacy API declarations for collection control, thread naming, synchronization naming/events, memory access annotations, state controls, and frame markers.

## Important APIs and Data Structures

- Platform macros define `ITT_OS_*`, `ITT_PLATFORM_*`, `ITTAPI_CDECL`, `STDCALL`, `ITTAPI`, and `LIBITTAPI`.
- `ITT_VERSIONIZE`, `INTEL_ITTNOTIFY_PREFIX`, `INTEL_ITTNOTIFY_POSTFIX`, and `ITTNOTIFY_NAME(name)` build versioned pointer variable names such as `__itt_pause_ptr_3_0`.
- `ITTNOTIFY_VOID`, `ITTNOTIFY_DATA`, and the domain-aware `ITTNOTIFY_*_D0` through `D6` macros guard calls through function pointers and return no-op values when the pointer is null.
- Legacy control APIs include `__itt_pause`, `__itt_resume`, and `__itt_detach`.
- Legacy thread APIs include `__itt_thr_name_set` and `__itt_thr_ignore`.
- Legacy synchronization APIs include `__itt_sync_set_name`, `__itt_notify_sync_name`, and prepare/cancel/acquired/releasing hooks.
- Legacy event APIs define `__itt_event`, `__itt_event_create`, `__itt_event_start`, and `__itt_event_end`.
- Memory and state APIs include `__itt_memory_read/write/update`, `__itt_state_t`, `__itt_obj_state_t`, `__itt_thr_state_t`, `__itt_obj_prop_t`, and `__itt_thr_prop_t`.
- Frame APIs define opaque `__itt_frame`, `__itt_frame_create`, `__itt_frame_begin`, and `__itt_frame_end`.

## Control Flow

The header selects platform and Unicode variants at preprocessing time. If `INTEL_NO_MACRO_BODY` is not defined and `INTEL_NO_ITTNOTIFY_API` is not defined, each public legacy name is turned into a guarded macro call through the corresponding versioned pointer. If `INTEL_NO_ITTNOTIFY_API` is defined, the public calls become no-ops or zero-return expressions. If `INTEL_NO_MACRO_BODY` is defined, the header exposes pointer names without replacing the function identifiers, which is how `ittnotify_static.cpp` can generate concrete pointer definitions and stubs.

Windows branches provide `A` and `W` declarations and map unsuffixed names according to `UNICODE`; POSIX branches expose a single narrow-string form. The header also avoids redeclaring some APIs when the newer `_ITTNOTIFY_H_` public header is already active.

## Dependencies

It includes `<stddef.h>` for `size_t`, `<tchar.h>` on Windows, and `<stdint.h>` plus optional `<wchar.h>` on non-Windows Unicode builds. It is designed to be included alongside the newer `ittnotify.h`, with `_ITTNOTIFY_H_` guards controlling overlap. Its `ITT_STUB` macro shape is simpler than `ittnotify_static.h` and expects only API, type, name, and args.

## Integration Points

The OpenMP runtime and older user code can continue using legacy ITT names while the static dispatcher resolves them through the same pointer table as newer APIs. `ittnotify_static.cpp` includes this header with `INTEL_NO_MACRO_BODY` so it gets declarations and naming macros without replacing calls. During legacy collector initialization, the dispatcher aliases newer thread and sync pointer variables to legacy collector symbols when only legacy support is detected.

## Risks

The public API is macro-driven, so taking function addresses, debugging call sites, or mixing `INTEL_NO_MACRO_BODY` settings can produce surprising behavior. `ITTNOTIFY_DATA` returns integer zero for unavailable functions, which must be type-compatible with the declared return. Unicode mapping changes symbol names on Windows and can break users that mix `A`, `W`, and unsuffixed forms. The header intentionally preserves deprecated APIs, so tests must distinguish compatibility from new functionality.

## Test and Build Signals

Useful compile checks include POSIX, Windows ANSI, Windows Unicode, `INTEL_NO_ITTNOTIFY_API`, and `INTEL_NO_MACRO_BODY` modes. Runtime smoke tests should verify that unavailable legacy APIs are no-ops, available pointer variables are invoked exactly once, and legacy sync/thread APIs are correctly bridged by the static dispatcher when a legacy-only collector is loaded.
