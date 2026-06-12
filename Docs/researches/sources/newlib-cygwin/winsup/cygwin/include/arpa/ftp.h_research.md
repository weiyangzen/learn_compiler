# Research: sources/newlib-cygwin/winsup/cygwin/include/arpa/ftp.h

## Purpose
Provides classic BSD FTP protocol constants for reply classes, transfer types, forms, structures, modes, record tokens, and block headers.

## Important APIs/Data Structures
It defines reply class constants `PRELIM`, `COMPLETE`, `CONTINUE`, `TRANSIENT`, and `ERROR`; type constants `TYPE_A`, `TYPE_E`, `TYPE_I`, `TYPE_L`; form, structure, mode, record, and block flag constants. Optional name arrays are emitted only when `FTP_NAMES` is defined.

## Control Flow
There is no runtime control flow. Conditional preprocessor blocks can define string-name arrays in exactly one translation unit.

## Dependencies
The header is self-contained and has no includes.

## Integration Points
FTP clients, servers, or protocol utilities include `<arpa/ftp.h>` to avoid hard-coded numeric constants. Optional arrays help diagnostics or command formatting when enabled.

## Risks
The optional arrays are definitions, not declarations, under `FTP_NAMES`; defining that macro in multiple translation units can cause duplicate symbols. Constants are legacy RFC-765 era values and do not implement modern FTP behavior by themselves.

## Test/Build Signals
Build tests should include the header with and without `FTP_NAMES`. Protocol tests can verify constants match expected wire values for FTP mode/type and block flags.
