# Research: sources/newlib-cygwin/include/xtensa-config.h

## Purpose
Defines compile-time Xtensa HAL-style configuration macros for a particular Xtensa core profile used by binutils/GCC support.

## Important APIs/Data Structures
Macros describe endianness, instruction options, arithmetic features, windowed ABI, register count, branch features, cache sizes and line widths, MMU support, debug registers, maximum instruction size, fetch width, and ABI constants.

## Control Flow
There is no runtime logic. Conditional compilation in Xtensa target code reads these macros to enable or disable instruction selection, ABI behavior, cache assumptions, and debug/MMU features.

## Dependencies
Standalone configuration header. It undefines before defining many macros to override previous configuration values.

## Integration Points
Used by Xtensa assembler, compiler, runtime, or simulator code that expects XCHAL/XSHAL feature macros.

## Risks
Configuration must match the actual target core. Incorrect feature bits can generate unsupported instructions or wrong ABI code. Macro `XSHAL_ABI` is defined before `XTHAL_ABI_WINDOWED`, relying on later macro expansion semantics.

## Test/Build Signals
Target builds should exercise conditional instruction support. Runtime or simulator tests should verify ABI, endianness, cache/MMU assumptions, and disabled floating-point behavior.
