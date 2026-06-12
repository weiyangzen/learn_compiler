# Research: sources/newlib-cygwin/winsup/cygwin/libstdcxx_wrapper.cc

## Purpose

`libstdcxx_wrapper.cc` defines wrapped C++ allocation and deallocation operators so Cygwin can route libstdc++ memory-management calls through per-process operator hooks.

## Important APIs/Data Structures

It declares and defines wrapped `operator new`, `operator new[]`, `operator delete`, and `operator delete[]` overloads, including sized, aligned, nothrow, and aligned-nothrow variants. Mangled wrapper names such as `__wrap__Znwm` and `__wrap__Znam` are attached with `__asm__`. Dispatch targets live under `user_data->cxx_malloc`.

## Control Flow

Each operator body immediately calls the corresponding function pointer in `user_data->cxx_malloc`, passing size, alignment, nothrow token, and pointer arguments as appropriate. There is no fallback logic in this file; the process data is expected to point either at user replacements or standard libstdc++ behavior.

## Dependencies

Dependencies are `winsup.h`, `cygwin-cxx.h`, `perprocess.h`, C++ allocation declarations, `std::nothrow_t`, `std::align_val_t`, and linker wrapping of C++ operators.

## Integration Points

This file is an ABI bridge between Cygwin, libstdc++, and optional user-provided operator new/delete replacements. It lets compiler/linker wrapping preserve C++ operator signatures while redirecting implementation.

## Risks

Risks include exact mangled-name compatibility, overload coverage for the active C++ standard, initialization ordering of `user_data->cxx_malloc`, and exception/noexcept behavior matching the declared operator contracts.

## Test/Build Signals

Build signals are successful C++ compilation and linker resolution of all wrapped allocation symbols. Tests should exercise normal, array, nothrow, aligned, sized delete, and replacement-operator paths, including early allocation during process startup.
