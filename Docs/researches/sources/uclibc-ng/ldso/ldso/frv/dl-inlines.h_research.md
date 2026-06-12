# Research: sources/uclibc-ng/ldso/ldso/frv/dl-inlines.h

## Purpose
Includes the generic FDPIC inline helper implementation for the FR-V port.

## Important APIs/Data Structures
No FR-V-local APIs are defined. The file re-exports the helpers from `../fdpic/dl-inlines.h`, including load-map and function-descriptor helpers.

## Control Flow
There is no FR-V-specific control flow in this wrapper.

## Dependencies
Depends entirely on the generic FDPIC inline header.

## Integration Points
Allows FR-V sysdep code to set `HAVE_DL_INLINES_H` and use the shared FDPIC implementation without duplicating it.

## Risks
Any generic FDPIC helper behavior applies directly to FR-V. FR-V-specific deviations cannot be expressed in this one-line wrapper.

## Test/Build Signals
Build success verifies include path correctness. Runtime signals are covered by FR-V FDPIC loading and function descriptor tests.
