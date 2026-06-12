# Research: sources/rust/library/std/src/sys/pal/windows/c/bindings.txt

## Purpose

`bindings.txt` is the `windows-bindgen` input file for the Windows C binding layer used by Rust's standard library platform abstraction. It asks the generator to emit `windows_sys.rs`, flatten the generated namespace, use raw `sys`-style declarations, avoid dependency crates, link imported functions through `windows_link`, and include only an explicit filter list of Win32, NT, Winsock, DNS, console, filesystem, process, synchronization, and security symbols.

## Important APIs and Data Structures

- Generator options: `--out windows_sys.rs`, `--flat`, `--sys`, `--no-deps`, and `--link windows_link` define the generated file name, layout, raw ABI style, dependency policy, and linker macro.
- Filter controls: `--filter` begins a 2,627-entry allowlist; `!INVALID_HANDLE_VALUE` is an explicit exclusion.
- Core Windows handle and pointer types include `HANDLE`, `HMODULE`, `HLOCAL`, `SOCKET`, `PCSTR`, `PCWSTR`, `PSTR`, and `PWSTR`.
- Filesystem/process APIs include `CreateFileW`, `ReadFile`, `WriteFile`, `CreateProcessW`, `GetFileInformationByHandle`, `SetFileInformationByHandle`, `MoveFileExW`, `CreatePipe`, and `DuplicateHandle`.
- Synchronization and thread APIs include SRW locks, condition variables, waitable timers, TLS functions, wait functions, thread creation, and `InitOnce` functions.
- Network APIs and structures include Winsock startup/cleanup, socket operations, `ADDRINFOA`, `SOCKADDR*`, `WSADATA`, `WSAPROTOCOL_INFOW`, error constants, and shutdown/socket option constants.
- NT-layer and security entries include `NtCreateFile`, `NtOpenFile`, `NtReadFile`, `NtWriteFile`, `RtlNtStatusToDosError`, ACL/security descriptor types, token access flags, and object attribute constants.

## Control Flow

This file has no runtime control flow. Its flow is build-time and declarative: `windows-bindgen` reads the options, applies the filter list, resolves the requested Windows metadata symbols, and writes the generated Rust module to `windows_sys.rs`. The output module then provides the actual function imports, constants, type aliases, structs, unions, callback signatures, and target-conditional ABI layouts consumed by the Windows platform layer.

The symbol ordering is also meaningful for maintainability: generator configuration appears first, then the allowlist. Adding a new Windows API normally means adding the API name plus any required types, flags, constants, callback typedefs, or dependent structures to this list, then regenerating `windows_sys.rs`.

## Dependencies

`bindings.txt` depends on the `windows-bindgen` tool and the Windows metadata known to that tool. It also depends on the Rust standard library build being able to compile a generated `windows_sys.rs` that uses `windows_link::link!`; because `--no-deps` is set, the generated bindings must not rely on external `windows-sys` crate modules.

The selected APIs refer to system DLLs indirectly through metadata: mostly `kernel32.dll`, with notable entries from `ws2_32.dll`, `ntdll.dll`, `advapi32.dll`, `userenv.dll`, and related Windows system surfaces.

## Integration Points

The direct integration point is the sibling generated file, `sources/rust/library/std/src/sys/pal/windows/c/windows_sys.rs`. The broader integration is Rust's Windows PAL C module, which can import a curated Windows ABI surface without depending on the external `windows-sys` crate.

Because the binding surface includes low-level filesystem, process, thread, console, environment, clock, random, TLS, socket, and NT status conversion APIs, changes here can affect many unrelated Windows `std` features after regeneration.

## Risks

The main risk is incompleteness: omitting a dependent structure, callback type, flag, or error constant can make regeneration fail or leave generated code unusable at compile time. The opposite risk is over-inclusion, which grows the platform ABI surface and may introduce symbols that are unavailable on some Windows versions.

ABI drift is also significant. Renaming a symbol, changing an exclusion, or using a different `windows-bindgen` version can change struct layout, callback signatures, return types, or DLL import declarations in `windows_sys.rs`. Since this file requests raw system bindings, downstream code must still handle unsafe pointer validity, handle ownership, encoding, lifetime, and error-code conventions.

## Test and Build Signals

Useful build signals are successful regeneration with `windows-bindgen`, a clean diff that only reflects intended binding changes, and successful Rust `std` builds for Windows targets. Important target coverage includes `x86`, `x86_64`, `aarch64`, `arm64ec`, and `arm`, because the generated file contains architecture-specific layouts.

Runtime signals are indirect: Windows `std` tests covering file I/O, process spawning, environment handling, console I/O, synchronization, time, randomness, and networking should continue to pass. Link errors for `windows_link`, unresolved imported functions, or layout mismatches in generated structs are strong indicators that this allowlist and the generated file have diverged.
