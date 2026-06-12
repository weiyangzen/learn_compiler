# Research: sources/newlib-cygwin/include/elf/vxworks.h

## Purpose
Defines VxWorks-specific ELF dynamic tags used to describe TLS data and variable ranges. It is a small ABI header consumed by linkers, loaders, and inspection tools.

## Important APIs/Data Structures
The public constants are `DT_VX_WRS_TLS_DATA_START`, `DT_VX_WRS_TLS_DATA_SIZE`, `DT_VX_WRS_TLS_DATA_ALIGN`, `DT_VX_WRS_TLS_VARS_START`, and `DT_VX_WRS_TLS_VARS_SIZE`. These occupy processor/vendor dynamic tag values in the `0x60000010` range.

## Control Flow
There is no control flow. Producers write these dynamic tags into ELF dynamic sections; consumers look up the tags and interpret their values while preparing TLS.

## Dependencies
The file depends only on surrounding ELF dynamic-section infrastructure. It does not include other headers.

## Integration Points
Used by VxWorks BFD/linker support, runtime loader TLS setup, and tools such as readelf that need to display or preserve vendor dynamic tags.

## Risks
Dynamic tag values are part of a platform ABI. A mismatch between linker output and runtime loader interpretation can break TLS initialization. The header does not encode validation rules, so consumers must check alignment, size, and range consistency.

## Test/Build Signals
Builds should verify inclusion by VxWorks ELF targets. Runtime or linker tests should check that TLS dynamic tags are emitted with expected values and decoded correctly from generated shared objects/executables.
