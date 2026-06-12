# Research: sources/newlib-cygwin/winsup/cygwin/lib/_cygwin_crt0_common.cc

## Purpose

`sources/newlib-cygwin/winsup/cygwin/lib/_cygwin_crt0_common.cc` fills the `per_process` handoff block used by Cygwin process and DLL startup, including libc hooks, constructors, fork metadata, and C++ allocator interposition state.

## Important APIs/Data Structures

`_cygwin_crt0_common`, weak `operator new/delete` symbol aliases, `__cygwin_cxx_malloc`, `per_process`, `per_process_cxx_malloc`, `cygwin_internal(CW_USER_DATA)`, `cygwin_premain0..3`, `_fmode`, pseudo-relocation bounds, data/BSS bounds, and `_pei386_runtime_relocator`.

## Control Flow

`_cygwin_crt0_common` obtains the Cygwin DLL `per_process` block, fills version and ABI fields, stores constructor/destructor and impure-pointer hooks, installs premain callbacks and malloc/C++ allocator pointers, records module/data/BSS/pseudo-relocation ranges for fork, forces the legacy pseudo-relocator symbol, and returns success to the caller startup stub.

## Dependencies

Direct dependencies are `winsup.h`, `crt0.h`, and `cygwin-cxx.h`, plus linker-provided symbols for constructors, destructors, image base, data/BSS ranges, pseudo-relocation lists, and wrapped C++ operators.

## Integration Points

This file is linked into the Cygwin runtime/libc support layer and is reached by applications through the public function names it implements.

## Risks

This is startup ABI code: structure-size, version, allocator, constructor, pseudo-relocation, or fork-range regressions can prevent programs from starting or make fork/C++ allocation fail later. Dynamically loaded DLL handling must avoid leaving stale allocator pointers after unload.

## Test/Build Signals

Build signals are successful startup object linkage for C and C++ programs, with weak operator references not pulling unnecessary C++ dependencies. Runtime signals include process startup, DLL attach, premain execution, atexit/destructor ordering, fork after startup, pseudo relocation, and C++17 allocator overload compatibility.
