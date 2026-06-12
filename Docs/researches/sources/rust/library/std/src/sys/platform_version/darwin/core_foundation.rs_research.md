# Research: sources/rust/library/std/src/sys/platform_version/darwin/core_foundation.rs

## Purpose

This file provides minimal dynamically loaded CoreFoundation bindings used to parse Apple `SystemVersion.plist` files without permanently exposing or linking CoreFoundation symbols.

## Important APIs/Data Structures

Important type aliases model CoreFoundation references and IDs. `CFHandle` owns a `dlopen` handle. The `dlsym_fn!` macro defines methods for `CFRelease`, `CFGetTypeID`, `CFDataCreateWithBytesNoCopy`, `CFPropertyListCreateWithData`, `CFString` functions, and `CFDictionary` functions. `kCFAllocatorNull` loads a static CoreFoundation symbol.

## Control Flow

`CFHandle::new` builds the CoreFoundation framework path, calls `dlopen` with `RTLD_LAZY | RTLD_LOCAL`, and panics on failure. Each generated method calls `dlsym`, panics if missing, transmutes the symbol to the expected function type, and invokes it.

## Dependencies

The file depends on libc `dlopen`, `dlsym`, `dlclose`, `dlerror`, root-relative path handling for simulators, C string conversion, and `run_path_with_cstr`.

## Integration Points

`darwin/mod.rs` uses `CFHandle` to parse PLists when sysctl version lookup is unavailable or unsuitable. It releases CF objects through `CFRelease` and closes the library in `Drop`.

## Risks

All symbol signatures must match CoreFoundation exactly. Panics are intentional because platform version lookup cannot silently fail. Dynamic loading path handling must account for simulator root prefixes.

## Test/Build Signals

Build signals are Apple target compilation. Runtime tests should parse real and fixture PLists, verify `dlopen`/`dlsym` availability on old OS versions, and ensure `dlclose` and CF releases run without leaks or crashes.
