# Research: sources/newlib-cygwin/include/os9k.h

## Purpose
Defines OS-9000 i386 module header constants, permission bits, type/language encodings, attribute/revision encodings, and the external common module header layout.

## Important APIs/Data Structures
`mh_com` models the fixed module header as byte arrays for on-disk fields. Pointer typedefs such as `Mh_exec`, `Mh_data`, `Mh_fman`, and `Mh_drvr` alias module categories. Macros include `MODSYNC`, `CRCCON`, `mktypelang`, `mkattrevs`, `MODNAME`, and permission masks.

## Control Flow
There is no runtime control flow. Consumers cast module bytes to `Mh_com`, validate magic with `MODSYNC`/`N_BADMAG`, calculate offsets, and interpret type, language, access, and lifecycle-entry fields.

## Dependencies
Standalone, but commented-out prototypes reference legacy OS-9000 types. The default `_MPF386` branch sets the module sync constant.

## Integration Points
Used by object or runtime tooling that needs OS-9000 module headers. It bridges binary module files and C code that validates, links, loads, or identifies modules.

## Risks
`N_M_PARITY` contains `unisgned short`, which will fail if the macro is expanded. `MODNAME` casts a four-byte array offset directly as a scalar field, so users must understand target byte order and representation. Several legacy declarations are disabled.

## Test/Build Signals
Include-only compilation should catch macro expansion issues. Binary fixture tests should validate magic, field offsets, parity length, and name-offset resolution against known OS-9000 modules.
