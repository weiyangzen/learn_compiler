# Research: sources/newlib-cygwin/libgloss/mips/include/mips/fpa.h

## Purpose
Acts as a compatibility include for MIPS floating-point control definitions. For MIPS32 or MIPS64 targets it delegates to `m32c1.h`.

## Important APIs/Data Structures
It introduces no direct API of its own. The exposed API is whatever `m32c1.h` provides, including FPU/MSA control register accessors and FCSR/FIR bit masks.

## Control Flow
The only control flow is a preprocessor condition: when `__mips` is `32` or `64`, include `<mips/m32c1.h>`; otherwise include nothing.

## Dependencies
Depends on the compiler-defined `__mips` value and on the availability of `<mips/m32c1.h>`.

## Integration Points
Serves older code that includes `<mips/fpa.h>` while centralizing the real definitions in the MIPS32 CP1 header.

## Risks
For targets where `__mips` is not exactly `32` or `64`, this header quietly provides no definitions. Callers that expect FPA macros may then fail later with less obvious errors.

## Test/Build Signals
Preprocess this header for `-mips32` and `-mips64` to confirm `m32c1.h` contents appear, and for unsupported target levels to confirm any consuming code handles the empty result.
