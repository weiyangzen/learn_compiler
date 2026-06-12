# Research: sources/musl/src/internal/locale_impl.h

## Purpose

Declares the internal locale representation used by locale, message catalog, and ctype/monetary/time conversion code.

## Important APIs/Data Structures

Data structures: `struct __locale_map`, `struct __locale_struct`.

Macros/constants: `_LOCALE_IMPL_H`, `LOCALE_NAME_MAX`, `LOC_MAP_FAILED`, `LCTRANS(msg, lc, loc)`, `LCTRANS_CUR(msg)`, `C_LOCALE`, `UTF8_LOCALE`, `CURRENT_LOCALE`, `CURRENT_UTF8`, `MB_CUR_MAX`.

## Control Flow

The file is organized around straight-line declarations or data definitions.

## Dependencies

Direct includes: `<locale.h>`, `<stdlib.h>`, `"libc.h"`, `"pthread_impl.h"`.

Subsystem dependency: private musl headers and hidden symbols; this surface is not a stable application ABI.

## Integration Points

Integrated through hidden/private musl references to `locale_impl` and the declarations/macros in this file.

## Risks

Internal ABI risk: many fields/macros are shared across translation units and sometimes assembly, so layout or semantic changes can break unrelated libc components.

## Test/Build Signals

Build signal: consumers should compile with this private header/source and its architecture-specific includes present. Runtime signal: covered indirectly by libc subsystem tests that exercise the declared helpers and edge-case ABI assumptions.
