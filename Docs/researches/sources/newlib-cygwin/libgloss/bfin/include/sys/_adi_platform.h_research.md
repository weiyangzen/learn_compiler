# Research: sources/newlib-cygwin/libgloss/bfin/include/sys/_adi_platform.h

## Purpose

`sys/_adi_platform.h` is the central platform-selection header for Blackfin-family builds. It chooses the correct chip-specific register-definition header based on target preprocessor symbols and whether the including translation unit is assembly or C/C++.

## Important APIs/Data Structures

- The public interface is preprocessor selection, not functions or types.
- For C/C++ (`!__ASSEMBLER__`), it includes `cdef*.h` chip headers, which conventionally provide C-facing register definitions.
- For assembly (`__ASSEMBLER__`), it includes `def*.h` chip headers, which conventionally provide raw assembly-friendly definitions.
- Supported selectors include many `__ADSPBF*__` parts, several `__AD*__`/`__MT*__` parts, BF50x/BF51x/BF52x/BF53x/BF54x/BF56x/BF59x/BF60x families, and BF592A.
- Unsupported targets fail with `#error Processor Type Not Supported`.

## Control Flow

The header first enters its include guard, then branches on `__ASSEMBLER__`. Inside each branch, a long `#if`/`#elif` chain tests target macros in a fixed order and includes the matching chip header. If no known target macro is defined, preprocessing stops with an error.

## Dependencies

This file depends on the compiler or build system defining exactly one appropriate processor macro, such as `__ADSPBF532__` or `__ADSPBF609__`. It also depends on the corresponding `cdef*.h` and `def*.h` headers being available on the include path.

## Integration Points

`sys/platform.h` wraps this file as the generic user-facing platform include. Any runtime, BSP, driver, startup, or application code that includes `sys/platform.h` is routed through this selector to the chip-specific register map.

## Risks

If no processor macro is defined, builds fail immediately. If multiple processor macros are defined, the first matching branch wins, which can silently select the wrong register map. The C/assembly split means a missing `__ASSEMBLER__` definition in assembler preprocessing can pull in C-facing headers, and the opposite can pull in assembly-oriented headers.

## Test/Build Signals

Preprocessor smoke tests should compile one C unit and one assembly-preprocessed unit for representative supported chips and confirm the expected `cdef*.h` or `def*.h` branch is selected. Unsupported or missing processor macros should produce `Processor Type Not Supported`.
