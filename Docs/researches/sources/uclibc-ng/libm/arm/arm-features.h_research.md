# Research: sources/uclibc-ng/libm/arm/arm-features.h

## Purpose
Centralizes ARM feature macros used by ARM libm/fenv code, especially whether VFP can be assumed and branch alignment defaults.

## Important APIs/Data Structures
Defines or normalizes `ARM_HAVE_VFP` when not compiling with `__SOFTFP__`, documents optional platform macros such as `ARM_ASSUME_NO_IWMMXT`, `ARM_ALWAYS_BX`, and `ARM_NO_INDEX_REGISTER`, and sets default `ARM_BX_ALIGN_LOG2` to 2.

## Control Flow
There is no runtime flow unless `ARM_HAVE_VFP` is provided as a runtime expression by a platform-specific header. Preprocessor logic turns hard-float builds into a constant VFP-present assumption.

## Dependencies
Depends on compiler ABI macros, especially `__SOFTFP__`. It is otherwise self-contained.

## Integration Points
Included by ARM fenv code such as `fclrexcpt.c` to decide whether VFP register access is legal.

## Risks
Incorrect ABI macro handling can make code access VFP registers on systems without VFP or skip VFP support where it is available. The feature macros are documented here but may need platform-specific definitions elsewhere.

## Test/Build Signals
Build signals include ARM hard-float builds seeing `ARM_HAVE_VFP=1` and soft-float builds requiring an external definition or handling absence. Runtime tests should cover VFP-present and VFP-absent behavior where supported.
