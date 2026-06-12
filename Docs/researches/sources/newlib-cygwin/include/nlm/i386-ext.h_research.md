# Research: sources/newlib-cygwin/include/nlm/i386-ext.h

## Purpose

`nlm/i386-ext.h` defines the i386 external fixed-header layout for NetWare Loadable Modules in BFD.

## Important APIs/Data Structures

`Nlm32_i386_External_Fixed_Header` contains byte-array fields for the NLM signature, version, DOS-style module name, code/data image offsets and sizes, uninitialized data size, custom data offset/size, module dependency offset/count, relocation fixup offset/count, external reference offset/count, public symbol offset/count, debug info offset/count, code start, exit procedure, check-unload procedure, module type, and flags.

## Control Flow

The header has no executable flow. An i386 NLM reader decodes this fixed header first, then follows the offsets and counts to code/data images, dependencies, relocation fixups, external references, publics, debug records, and entry/exit procedures.

## Dependencies

The layout relies on common NLM constants for field meanings and on BFD byte-conversion code for all four-byte fields. Unlike some other NLM target headers, this i386 layout has no padding after the 14-byte module name.

## Integration Points

It integrates i386-specific external header parsing with the generic NLM backend and internal fixed-header representation in `nlm/internal.h`.

## Risks

The lack of padding is target-specific; reusing a padded layout from Alpha, PowerPC, or SPARC would shift every following field. Offset values can legitimately point to EOF for absent custom/debug data, so consumers must distinguish absent data from malformed offsets.

## Test/Build Signals

Build signals include successful inclusion in i386 NLM BFD code. Runtime signals include exact fixed-header field offsets, correct conversion of all 4-byte quantities, valid section and table offset/count traversal, and safe handling of absent custom or debug info.
