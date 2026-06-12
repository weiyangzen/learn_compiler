# Research: sources/valgrind/coregrind/m_ume/priv_ume.h

## Purpose

`m_ume/priv_ume.h` is the private interface connecting the common UME exec dispatcher with platform-specific executable loaders and script loading. It exposes only the internal functions needed by files in `coregrind/m_ume`.

## Important APIs and Data Structures

- `VG_(do_exec_inner)(const HChar *exe, ExeInfo *info)` is the recursive/internal execution loader used by scripts and the top-level dispatcher.
- `VG_(match_ELF)()` and `VG_(load_ELF)()` are declared for Linux, Solaris, and FreeBSD builds.
- `VG_(match_macho)()` and `VG_(load_macho)()` are declared for Darwin builds.
- `VG_(match_script)()` and `VG_(load_script)()` are declared for all supported UME platforms.
- The header includes `pub_core_ume.h` for the `ExeInfo` contract shared across loaders.

## Control Flow

There is no runtime control flow in this header. At compile time, OS macros choose the native binary loader declarations and reject unknown OS configurations. `main.c` consumes these declarations to build its handler table, while `script.c` uses `VG_(do_exec_inner)()` to recursively load the interpreter named by a hash-bang line.

## Dependencies

The header depends on Valgrind OS configuration macros (`VGO_linux`, `VGO_darwin`, `VGO_solaris`, `VGO_freebsd`), basic Valgrind types, and the public UME `ExeInfo` definition.

## Integration Points

This file is the narrow private boundary among `main.c`, `elf.c`, `macho.c`, and `script.c`. It prevents the common dispatcher from including platform-loader implementation details while still allowing script execution to re-enter the binary loader pipeline for interpreters.

## Risks

Conditional declarations must match the corresponding implementation guards exactly. A missing or mismatched OS branch breaks compilation or leaves `exe_handlers[]` with unavailable functions. The cast used by `main.c` for `VG_(load_script)` depends on compatible parameter usage despite `load_script` taking a mutable `HChar *name`.

## Test and Build Signals

Build signals are the primary validation: all supported UME OS targets should compile with exactly one native loader family plus script support. Runtime signals are indirect and include successful ELF/Mach-O/script handler dispatch and recursive interpreter loading through `VG_(do_exec_inner)()`.
