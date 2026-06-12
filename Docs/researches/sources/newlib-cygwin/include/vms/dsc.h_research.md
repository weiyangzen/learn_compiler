# Research: sources/newlib-cygwin/include/vms/dsc.h

## Purpose
Defines Alpha VMS descriptor data types, descriptor classes, and external descriptor layouts.

## Important APIs/Data Structures
Constants `DSC__K_DTYPE_*` enumerate scalar, string, numeric, floating, descriptor, pointer, and date-time data types. `DSC__K_CLASS_*` enumerates descriptor classes. Structures include `vms_dsc`, `vms_dsc64`, `vms_dsc_nca`, and `vms_dsc_ubs`.

## Control Flow
Consumers inspect `dtype` and `bclass`, then interpret the remaining pointer, length, bounds, or bit-position fields according to descriptor class.

## Dependencies
Standalone header; external users supply conversion logic for byte-array fields.

## Integration Points
Used by VMS object/debug/image readers to decode language and runtime descriptors.

## Risks
Mixing 32-bit and 64-bit descriptor formats can misread pointers and lengths. The structure only declares common fixed parts; class-specific trailing data may follow externally.

## Test/Build Signals
Tests should cover scalar, string, non-contiguous array, unaligned bit string, and 64-bit descriptor fixtures.
