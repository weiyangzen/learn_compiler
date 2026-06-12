# Research: sources/newlib-cygwin/include/vms/eiha.h

## Purpose
Defines the Alpha VMS Extended Image Activation record that stores transfer addresses and optional shared-image initialization address.

## Important APIs/Data Structures
`struct vms_eiha` contains size, spare data, four split high/low transfer address slots, and `inishr` high/low fields used when `EIHD__M_INISHR` is set.

## Control Flow
Image readers locate activation data from `vms_eihd.activoff`, decode transfer addresses in order, and optionally use the shared-image initialization field.

## Dependencies
Standalone header, but comments reference `EIHD__V_INISHR`/`EIHD__M_INISHR` semantics from `eihd.h`.

## Integration Points
Used by VMS image loaders and BFD image readers to determine entry points and initialization hooks.

## Risks
Addresses are split into external byte-array halves and must be combined correctly. The fourth transfer address must be zero per comment and should be validated.

## Test/Build Signals
Image fixture tests should cover one to three transfer addresses, zero fourth address, shared initialization, and 64-bit address reconstruction.
