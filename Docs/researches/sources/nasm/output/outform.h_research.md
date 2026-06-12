# Research: sources/nasm/output/outform.h

## Purpose

`outform.h` is the compile-time binding layer between NASM and its output format drivers. It lets builds include or exclude output backends with `OF_*` macros, declares the available `struct ofmt` objects, generates the driver and alias arrays when included by `outform.c`, and declares output/debug format lookup and listing APIs.

## Important APIs and Data Structures

The preprocessor configuration API includes `OF_ONLY`, `OF_ALL`, `OF_DOS`, `OF_UNIX`, `OF_OTHERS`, individual `OF_<name>` enables, individual `OF_NO_<name>` disables, and `OF_DEFAULT`. The default configuration enables all listed formats and defaults to `of_bin`.

The header declares extern `struct ofmt` objects for binary-related formats, a.out, COFF, ELF32, ELFx32, ELF64, AS86, OBJ/OBJ2, Win32/Win64, IEEE, Mach-O, and debug trace output.

When `BUILD_DRIVERS_ARRAY` is defined, it defines `drivers`, a null-terminated array of enabled output formats, and `ofmt_aliases`, a null-terminated alias table for selected compatibility names.

The declared public functions are `ofmt_find`, `dfmt_find`, `ofmt_list`, and `dfmt_list`. It also declares `null_debug_form`.

## Control Flow

The header's control flow is preprocessor-driven. Unless `OF_ONLY` is set, `OF_ALL` is defaulted on. Group macros expand into individual format enables. `OF_NO_*` macros are applied after group enables so they can remove specific formats. `OF_DEFAULT` is defaulted if missing.

When included by normal source files, the header provides extern declarations and function prototypes. When included by `outform.c` with `BUILD_DRIVERS_ARRAY`, it emits the actual driver and alias arrays using the final preprocessor configuration.

## Dependencies

The header includes `nasm.h` for `struct ofmt`, `struct dfmt`, `struct ofmt_alias`, and related declarations. It assumes the concrete output drivers define the declared `of_*` objects when their corresponding `OF_*` macros are enabled.

## Integration Points

Every output backend participates by defining a `const struct ofmt` matching one of the extern declarations. `outform.c` uses this header to build the runtime registry. NASM command-line handling and help output depend on the lookup/list functions declared here.

Build systems integrate with this file by passing `OF_*` macros. The order of entries in `drivers` controls listing order and primary lookup traversal. The alias table controls compatibility format names, such as `elf` for `elf32` and `win` for `win32`.

## Risks

Configuration mistakes can declare a format without compiling its implementation, causing link failures. Adding a new backend requires updating extern declarations, `OF_ALL`/group handling if appropriate, `OF_NO_*` handling, and the `drivers` array. Alias entries must be guarded by the same format macros as their targets. `OF_ALL` includes `OF_DBG` in this copy despite comments saying debug output is normally special, so build expectations should be checked against actual macro behavior.

## Test and Build Signals

Build tests should exercise default configuration, `OF_ONLY` minimal configurations, group macros, individual enables, individual disables, and custom `OF_DEFAULT`. Runtime tests should confirm enabled drivers are listed and findable, disabled drivers are absent, aliases resolve only when targets are compiled, and debug format listing works for formats that expose debug arrays.
