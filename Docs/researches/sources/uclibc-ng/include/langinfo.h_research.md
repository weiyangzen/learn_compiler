# Research: sources/uclibc-ng/include/langinfo.h

## Purpose
Defines uClibc-ng's `<langinfo.h>` locale item namespace and `nl_langinfo()` query API. It exposes identifiers for date/time, monetary, numeric, message, codeset, and GNU locale-name information.

## Important APIs/Data Structures
The central type is `nl_item from <nl_types.h>. _NL_ITEM(category,index)`, `_NL_ITEM_CATEGORY()`, `and _NL_ITEM_INDEX() encode and decode item ids using shifts from bits/uClibc_locale.h. The large enum publishes constants such as ABDAY_1`, `D_T_FMT`, `CODESET`, `CRNCYSTR`, `RADIXCHAR`, `YESEXPR`, `and optional NL_LOCALE_NAME. APIs are nl_langinfo() and`, `when xlocale is enabled`, `nl_langinfo_l()`.

## Control Flow
The file builds a dense enum grouped by locale category. Feature-test macros expose GNU/XPG names while many glibc-wide or wide-character entries are disabled with `#if 0`.

## Dependencies
Depends on `<nl_types.h>`, `bits/uClibc_locale.h`, `and conditionally <xlocale.h>`.

## Integration Points
Integrates with locale storage, `locale.h category constants`, `and C library formatting routines such as strftime`, `printf`, and message handling.

## Risks
Encoded item values are ABI-sensitive. Changing category shifts, enum order, or feature gates can break compiled consumers or locale table lookup.

## Test/Build Signals
Builds should verify `nl_langinfo(CODESET)`, time/month constants, and `nl_langinfo_l()` only under `__UCLIBC_HAS_XLOCALE__`.
