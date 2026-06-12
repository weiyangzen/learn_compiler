# Research: sources/newlib-cygwin/winsup/cygwin/udis86/types.h

## Purpose
Defines the public udis86 data model used by Cygwin and standalone disassembler clients.

## Important APIs/data structures
Important definitions are `enum ud_type`, `union ud_lval`, `struct ud_operand`, and `struct ud`; `struct ud` carries input hooks/buffers, translator and symbol resolver callbacks, output buffers, mode/vendor/prefix state, decoded operands, mnemonic, table pointers, and opaque user data.

## Control flow
The header only declares state; runtime code initializes `ud_t`, feeds bytes through input hooks or buffers, decodes into `operand[3]`, and reads instruction metadata through API functions.

## Dependencies
Uses integer types, optional `FILE`, `UD_ATTR_PACKED`, generated `itab.h`, and conditional `__INSIDE_CYGWIN__`, `__KERNEL__`, and `__UD_STANDALONE__` gates.

## Integration points
`fastcwd.cc` uses `ud_t`, `ud_operand_t`, register constants, and operand constants to interpret decoded `ntdll` instructions.

## Risks
Changing `struct ud` layout or enum ordering can break decoder internals and ABI expectations; conditional standalone handling is sensitive to platform header availability.

## Test/build signals
Compilation of `udis86.c` and `fastcwd.cc` validates the contract; functional signal is successful decoding of known x86_64 instruction streams.
