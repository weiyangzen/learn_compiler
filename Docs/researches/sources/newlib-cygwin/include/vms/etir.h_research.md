# Research: sources/newlib-cygwin/include/vms/etir.h

## Purpose
Defines Alpha VMS Extended Text Information and Relocation command codes and command header layout.

## Important APIs/Data Structures
Constants divide ETIR commands into stack, store, operate, control, and store-conditional ranges. `struct vms_etir` is the common command header with command/record type and size. `ETIR__C_HEADER_SIZE` is the fixed header size.

## Control Flow
ETIR parsers iterate command streams, switch on command codes, manipulate a relocation/value stack, emit bytes, perform arithmetic operations, set relocation bases, and apply conditional stores.

## Dependencies
Standalone command-code header.

## Integration Points
Used by VMS object linkers/readers to apply text/data initialization and relocation records.

## Risks
Command streams are interpreter-like; malformed sizes or stack underflow can corrupt relocation handling. Some comments contain typos, but numeric command values are ABI.

## Test/Build Signals
Tests should cover each command range, stack operations, stores, arithmetic operations, relocation-base controls, conditional stores, and invalid stream rejection.
