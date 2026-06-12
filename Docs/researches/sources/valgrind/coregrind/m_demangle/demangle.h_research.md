# Research: sources/valgrind/coregrind/m_demangle/demangle.h

## Purpose
This header defines the libiberty demangler interface used inside Valgrind's `m_demangle` copy. It provides demangling option bits, style selectors, public language demangler declarations, callback types, and the C++ ABI demangle component tree API.

## Important APIs/Data Structures
- Option flags: `DMGL_PARAMS`, `DMGL_ANSI`, `DMGL_VERBOSE`, `DMGL_TYPES`, `DMGL_GNU_V3`, `DMGL_GNAT`, `DMGL_DLANG`, `DMGL_RUST`, and `DMGL_NO_RECURSE_LIMIT`.
- Style enum: `enum demangling_styles` with auto, GNU v3, Java, GNAT, D, and Rust modes.
- Public functions: `ML_(cplus_demangle)`, `cplus_demangle_set_style`, `cplus_demangle_name_to_style`, `ada_demangle`, `dlang_demangle`, `rust_demangle_callback`, and `rust_demangle`.
- Callback type: `demangle_callbackref`.
- Component model: `enum demangle_component_type`, `struct demangle_component`, constructor/destructor kind enums, fill helpers, component parsing, and component printing callbacks.

## Control Flow
As a header, this file does not execute control flow directly. It shapes the dispatch flow used by demangler implementations: callers select options and styles, demanglers parse mangled text into either direct output or a `demangle_component` tree, then print the resulting tree through allocated strings or callbacks.

## Dependencies
- Avoids direct libiberty include under Valgrind with `#if 0`.
- Exposes C linkage for C++ consumers.
- Uses standard C-like types such as `size_t` and implementation-specific `ML_` naming supplied by surrounding Valgrind headers and build configuration.

## Integration Points
- Included by `demangle.c`, `d-demangle.c`, and `rust-demangle.c`, and by other libiberty-derived demangler sources in the same module.
- `VG_(demangle)` uses `DMGL_ANSI | DMGL_PARAMS` and language-specific declarations from this header.
- The component-tree API is the contract between parser and printer portions of the GNU v3 C++ demangler.

## Risks
- The large `enum demangle_component_type` is ABI-like within the demangler: parser/printer mismatches can break C++ symbol rendering.
- Global demangling style state is explicitly not thread-safe.
- Recursion-limit options affect safety; `DMGL_NO_RECURSE_LIMIT` can permit stack exhaustion on pathological symbols.
- Header updates from newer libiberty can require synchronized changes in parser, printer, and Valgrind compatibility code.

## Test/Build Signals
- Build signals are successful compilation of every demangler source that includes this header and agreement on all component enum values.
- Tests should exercise option combinations, callback and allocated-string APIs, style-name lookup, constructors/destructors, Rust and D entry points, and recursion-limit behavior.
- A useful compatibility signal is that existing C++ ABI symbols still print identically after header updates.
