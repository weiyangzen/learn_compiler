# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/riscv32/createthread.c

## Purpose
Binds the generic NPTL thread creation implementation to the riscv32 TLS argument convention via `TLS_VALUE`.

## Important APIs/Data Structures
Exposes/implements no standalone runtime symbol. Key macros/constants include `TLS_VALUE`.

## Control Flow
The file defines the TLS argument expression expected by the generic creator, then includes the shared creator body so the generated code uses the architecture ABI.

## Dependencies
Includes `<sysdeps/pthread/createthread.c>`. Defines or overrides `TLS_VALUE`.

## Integration Points
Included into the architecture NPTL build to instantiate the shared pthread creation path.

## Risks
An incorrect TLS value convention prevents new threads from starting with valid thread descriptors and is usually observed as early crashes.

## Test/Build Signals
Primary signal is successful target build plus focused NPTL runtime coverage for this API family.
