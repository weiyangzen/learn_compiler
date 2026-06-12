# Research: sources/newlib-cygwin/include/nlm/ppc-ext.h

## Purpose

`nlm/ppc-ext.h` defines PowerPC-specific external NLM structures for BFD. It includes obsolete old-format prefix/relocation declarations behind `OLDFORMAT` and the active PowerPC fixed-header layout.

## Important APIs/Data Structures

Under `OLDFORMAT`, `struct nlm32_powerpc_external_prefix_header` defines the `AppleNLM` prefix with version, origins, and creation date, while `struct nlm32_powerpc_external_reloc` mirrors an XCOFF dynamic relocation. The active `Nlm32_powerpc_External_Fixed_Header` contains the common fixed NLM fields with a two-byte `pad1` after `moduleName`, followed by offsets, sizes, counts, procedure offsets, module type, and flags.

## Control Flow

The header has no functions. PowerPC NLM readers decode the fixed header and, when compiled for old-format handling, may first recognize the old prefix and relocation layout. Parsed offsets then drive loading of code/data, relocations, external references, publics, debug information, and entry/exit procedures.

## Dependencies

The file depends conceptually on NLM common constants and BFD byte-conversion routines. Old-format relocation interpretation also depends on XCOFF-style relocation semantics.

## Integration Points

It integrates PowerPC NLM object support with the generic NLM fixed-header and relocation processing paths. The `OLDFORMAT` block documents compatibility with earlier Apple-style PowerPC NLM files.

## Risks

The old-format declarations are conditional and may be untested in normal builds. The active fixed header has target-specific padding after `moduleName`; using the i386 no-padding layout would corrupt field offsets. Old relocation symbol-index meanings differ from general dynamic symbol table assumptions and need target-specific handling.

## Test/Build Signals

Build signals include clean compilation with and without `OLDFORMAT`. Runtime signals include exact PowerPC fixed-header offsets, correct handling of the two-byte padding, valid offset/count traversal, and old-format prefix/relocation recognition when that mode is enabled.
