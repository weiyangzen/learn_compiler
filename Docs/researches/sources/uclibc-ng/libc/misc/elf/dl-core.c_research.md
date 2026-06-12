# Research: sources/uclibc-ng/libc/misc/elf/dl-core.c

## Purpose

`dl-core.c` pulls dynamic-linker symbol support into static libc builds. It is intentionally rejected for shared libc builds.

## Important APIs/Data Structures

- Build guard: `#ifdef SHARED` raises a compile-time error.
- Included implementation: `../../../ldso/ldso/dl-symbols.c` when not shared.
- Purpose is symbol/function availability rather than local function definitions.

## Control Flow

The preprocessor stops compilation if `SHARED` is defined. Otherwise it includes the loader's `dl-symbols.c` directly so the static libc object contains the dynamic-linking support symbols it needs.

## Dependencies

It depends on the ldso source path and on the build system adding the correct ldso include paths through `Makefile.in`.

## Integration Points

It integrates static libc with dynamic loader internals used by other ELF support code in this directory.

## Risks

The direct include creates tight coupling to the ldso source layout and symbol definitions. Accidentally compiling it into shared libc is explicitly unsupported and fails the build.

## Test/Build Signals

Build signal is successful static-only compilation and a deliberate error in shared mode. Link tests should confirm static libc resolves required ldso support symbols.
