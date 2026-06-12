# Research: sources/newlib-cygwin/include/nlm/sparc32-ext.h

## Purpose

`nlm/sparc32-ext.h` defines the SPARC 32-bit external fixed-header layout for NetWare Loadable Modules in BFD.

## Important APIs/Data Structures

`Nlm32_sparc_External_Fixed_Header` contains byte-array fields for the signature, version, DOS-style module name, two-byte padding, code/data image offsets and sizes, uninitialized data size, custom data offset/size, dependency offset/count, relocation fixup offset/count, external reference offset/count, public symbol offset/count, debug info offset/count, code start, exit procedure, check-unload procedure, module type, and flags.

## Control Flow

There is no executable flow. A SPARC NLM reader decodes the fixed header, converts each four-byte external field, and follows offsets and counts to the rest of the NLM file.

## Dependencies

The header depends on common NLM field semantics and BFD endian/byte conversion. The layout is SPARC-specific because of the padding after `moduleName`.

## Integration Points

It connects SPARC 32-bit NLM external files to the generic internal fixed-header representation in `nlm/internal.h`.

## Risks

Padding must be preserved exactly. If consumers reuse the i386 layout or ignore the pad bytes, all subsequent offsets shift. As with other NLM headers, absent custom/debug data may be represented by EOF offsets and should not be treated as ordinary in-file ranges without validation.

## Test/Build Signals

Build signals include clean inclusion in SPARC NLM backend code. Runtime signals include matching expected fixed-header size and offsets, correct conversion of offset/count fields, safe traversal of relocation/external/public/debug tables, and graceful handling of missing optional data.
