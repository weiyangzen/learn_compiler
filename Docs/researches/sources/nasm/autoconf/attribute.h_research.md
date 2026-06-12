# Research: sources/nasm/autoconf/attribute.h

## Purpose
Defines the `ATTRIBUTE(x)` macro used by Autoconf probes to test compiler attribute syntax.

## Important APIs/data structures
Defines `MODERN_ATTRIBUTE(x)` as `[[x]]` and conditionally defines `ATTRIBUTE(x)` to either modern attribute syntax or GNU `__attribute__((x))`.

## Control flow
Preprocessor checks prefer modern C++/C attribute feature probes when not compiling under `__GNUC__`; otherwise they fall back to GNU attribute syntax.

## Dependencies
Used by `pa_attribute_syntax.m4` and attribute probe macros. It relies on compiler-provided `__has_cpp_attribute`, `__has_c_attribute`, or `__has_attribute` when available.

## Integration points
Included inside generated Autoconf test programs that probe attributes such as `noreturn`, `format`, `malloc`, `pure`, and `alloc_size`.

## Risks
The comments note some compilers mishandle `defined()` and some support GCC syntax without clear predefined macros. Probe results must validate the chosen syntax.

## Test/build signals
Signals come from configure checks in `PA_COMMON_ATTRIBUTES`. A failing attribute syntax choice should cause individual attribute probes to fail rather than poisoning normal compilation.
