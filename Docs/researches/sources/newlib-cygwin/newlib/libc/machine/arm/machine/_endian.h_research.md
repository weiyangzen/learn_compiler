# Research: sources/newlib-cygwin/newlib/libc/machine/arm/machine/_endian.h

Purpose: Defines ARM machine byte-order constants for inclusion through `<machine/endian.h>`.

Important APIs/data structures: Defines `_LITTLE_ENDIAN`, `_BIG_ENDIAN`, `_PDP_ENDIAN`, and `_BYTE_ORDER`, selecting big-endian when `__ARMEB__` is defined and little-endian otherwise.

Control flow: Preprocessor-only; it errors if included directly without `__MACHINE_ENDIAN_H__`.

Dependencies: Depends on the wrapper header defining `__MACHINE_ENDIAN_H__` and compiler macro `__ARMEB__`.

Integration points: Provides endian constants used by ARM newlib headers and code.

Risks: Direct inclusion is intentionally rejected; endian selection relies on compiler target macros.

Test/build signals: Preprocessor tests should show `_BYTE_ORDER` changes between ARM little-endian and big-endian targets.
