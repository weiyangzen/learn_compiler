# Research: sources/newlib-cygwin/include/demangle.h

## Purpose
This header declares the libiberty demangling interface used by binutils, GCC-adjacent tools, and debuggers. It covers demangling option bits, style selection, C++/Java/Ada/D demangler entry points, callback-based output, and the GNU V3 demangler component tree API.

## Important APIs/Data Structures
Important option macros are `DMGL_PARAMS`, `DMGL_ANSI`, `DMGL_JAVA`, `DMGL_VERBOSE`, `DMGL_TYPES`, return-type controls, and style bits such as `DMGL_GNU_V3`, `DMGL_GNAT`, and `DMGL_DLANG`. Public data includes `enum demangling_styles`, `current_demangling_style`, `libiberty_demanglers`, `demangle_callbackref`, constructor/destructor kind enums, `enum demangle_component_type`, and `struct demangle_component`. Major functions include `cplus_demangle`, `cplus_demangle_v3`, `java_demangle_v3`, `ada_demangle`, `dlang_demangle`, style setters, component constructors, `cplus_demangle_v3_components`, `cplus_demangle_print`, and callback variants.

## Control Flow
Callers choose options and style, call a demangler, and either receive a malloc-owned string or stream output through callbacks. The V3 path can parse mangled input into a `demangle_component` tree, let callers inspect or construct trees, then print the tree through allocating or callback APIs.

## Dependencies
The header includes `libiberty.h` and uses `size_t`, `malloc`/`free` ownership conventions, and C/C++ linkage guards. Implementation lives in libiberty source files such as C++ demangler, Java demangler, and language-specific demanglers.

## Integration Points
It is consumed by symbol display paths in tools such as objdump, nm, c++filt, GDB, and linkers. The global `current_demangling_style` and style-name table connect command-line options to demangler behavior.

## Risks
`set_cplus_marker_for_demangling` and `current_demangling_style` are global state and are explicitly risky for multithreaded callers. The component tree API exposes internal structural assumptions, so enum changes can affect external users. Return ownership differs between string and callback APIs.

## Test/Build Signals
Signals include libiberty build success, c++filt and nm demangling tests across supported styles, callback demangler tests under allocation-failure scenarios, and constructor/destructor classification tests for GNU V3 ABI symbols.
