# Research: sources/uclibc-ng/include/nl_types.h

## Purpose

`nl_types.h` supplies the minimal X/Open message catalog type surface used by locale/message APIs, while uClibc-ng leaves the catalog functions disabled in this header.

## Important APIs and Data Structures

It defines `NL_SETD`, `NL_CAT_LOCALE`, `nl_catd as void *`, `and nl_item as int when strict headers do not suppress the catalog extensions. Prototypes for catopen`, `catgets`, `and catclose are present only inside #if 0`.

## Control Flow

There is no runtime path. Inclusion exposes types and constants; actual message catalog open/get/close calls are unavailable from this header as shipped.

## Dependencies

The header depends on `<features.h>` for `__UCLIBC_STRICT_HEADERS__` and declaration namespace macros.

## Integration Points

It integrates with code that includes `<nl_types.h>` for compatibility, especially source that also uses `<langinfo.h>` and expects `nl_item`.

## Risks

Risk comes from partial compatibility: programs that only need types compile, but programs requiring catalog functions may fail or need alternate feature configuration.

## Test and Build Signals

Signals include compiling under strict and non-strict header modes and checking that no unresolved catalog function assumptions enter builds that target this uClibc-ng configuration.
