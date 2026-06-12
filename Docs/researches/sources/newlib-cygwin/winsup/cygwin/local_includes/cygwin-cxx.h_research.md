# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygwin-cxx.h

## Purpose

`cygwin-cxx.h` declares C++ allocation hook metadata used by Cygwin per-process initialization. It provides function pointers for global new/delete variants across standard, nothrow, sized, and aligned allocation forms.

## Important APIs and Data Structures

- The header requires C++ and includes `<new>`.
- `per_process_cxx_malloc` stores pointers for `operator new`, array new, delete, array delete, nothrow variants, C++14 sized delete, and C++17 aligned allocation/deallocation combinations.
- `default_cygwin_cxx_malloc` is the default hook table defined in `cxx.cc`.

## Control Flow

During process/module setup, a `per_process` structure can point to a `per_process_cxx_malloc` table. Cygwin uses that table to call the correct allocation or deallocation function for the C++ ABI variant requested. If no custom table is supplied, the default Cygwin table provides the implementation.

## Dependencies

The header depends on C++ compilation, `<new>`, `std::size_t`, `std::nothrow_t`, and `std::align_val_t`.

## Integration Points

It integrates Cygwin process startup and module metadata with C++ runtime allocation functions. It is relevant to C++ programs and DLLs that need allocation hooks consistent with the Cygwin runtime.

## Risks

The function-pointer table is ABI-sensitive: missing or misordered entries can route C++ allocation/deallocation to the wrong function, especially for sized or aligned delete. C source files must not include this header. Toolchains without the expected C++17 aligned allocation declarations would fail compilation.

## Test and Build Signals

Build signals include C++-only inclusion and successful compilation with the configured C++ standard library. Runtime signals include correct global new/delete behavior for scalar, array, nothrow, sized, and aligned forms, especially across module boundaries.
