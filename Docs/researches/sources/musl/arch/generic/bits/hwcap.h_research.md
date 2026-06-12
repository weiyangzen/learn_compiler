# Research: sources/musl/arch/generic/bits/hwcap.h

## Purpose
This 0-line musl header provides generic fallback definitions for musl architectures that do not override this bits/header contract; it declares hardware capability bit names exposed through auxiliary vector handling for CPU feature selection. It belongs to the aux vector and CPU-feature probing surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- No macros or constants are declared in this file.
- No named structs or typedefs are declared in this file.

Key extracted surface: no exported preprocessor or C symbols; its value is the file-level presence or empty override in the include selection path.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Used as the fallback include directory after the active architecture directory when no target-specific header exists.

## Integration Points
This file integrates with getauxval(AT_HWCAP) users and optimized routines. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Because this is a small ABI header, the main risk is accidental divergence from kernel or compiler-provided target definitions.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
