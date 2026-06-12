# Research: sources/sparse/machine.h

## Purpose
`machine.h` defines compile-time native machine, ABI, endian, floating-point ABI, and operating-system constants used by sparse target defaults.

## Important APIs/Data Structures
- `ARCH_BIG_ENDIAN` detects compiler byte order macros.
- `enum bitness` defines LP32, X32, LP64, and LLP64 models; `ARCH_M64_DEFAULT` selects a default from compiler macros.
- `enum machine` enumerates supported CPU families and `MACH_NATIVE` selects the host architecture.
- `enum fp_abi` and `FP_ABI_NATIVE` describe hard/soft/hybrid floating-point ABI.
- OS constants and `OS_NATIVE` select host OS family.

## Control Flow
There is no runtime control flow. Preprocessor conditionals choose compile-time constants.

## Dependencies
The header is self-contained and relies only on compiler predefined macros.

## Integration Points
Target/options code can use these constants to initialize default machine behavior, type sizes, ABI decisions, and OS-specific predefined macros.

## Risks
Host detection can be wrong on cross-compilation, unusual compilers, or architectures not covered by the macro list. New architectures require both enum additions and preprocessor detection.

## Test/Build Signals
Build on representative architectures and inspect selected `MACH_NATIVE`, `ARCH_M64_DEFAULT`, `FP_ABI_NATIVE`, `ARCH_BIG_ENDIAN`, and `OS_NATIVE`. Cross-compile configurations need explicit tests because host macros may not match target expectations.
