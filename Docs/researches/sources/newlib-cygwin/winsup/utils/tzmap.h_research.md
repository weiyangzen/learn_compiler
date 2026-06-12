# Research: sources/newlib-cygwin/winsup/utils/tzmap.h

## Purpose

`tzmap.h` is an auto-generated lookup table mapping Windows timezone key names plus ISO 3166-1 country codes to POSIX/IANA timezone IDs. It is included directly by `tzset.c`.

## Important APIs and Data Structures

- The file defines `const tzmap[]`, an array of anonymous structures with `PCWSTR win_tzkey`, `PCWSTR country`, and `PCWSTR posix_tzid`.
- Empty country strings represent territory `001` or fallback/default mappings.
- Some `posix_tzid` fields contain multiple space-separated IANA zone names; `tzset.c` prints only the first token.

## Control Flow

There is no executable control flow in this header. Its ordering is significant to `tzset.c`: entries are sorted by Windows timezone key and country so the lookup can remember the first matching key as a fallback while searching for an exact country match.

## Dependencies

The table depends on `PCWSTR` being defined by Windows headers before inclusion. It is generated from Unicode CLDR data plus manual mappings in `tzmap-from-unicode.org`.

## Integration Points

`tzset.c` uses `TZMAP_SIZE` over this array to map `DYNAMIC_TIME_ZONE_INFORMATION.TimeZoneKeyName` and user country to a printable POSIX timezone identifier.

## Risks

The data can become stale as CLDR or Windows timezone names change. Multiple-zone entries require consumers to know that only the first token is selected. Because this is a header with a data definition, including it from more than one translation unit would create duplicate definitions.

## Test and Build Signals

Build signals include successful inclusion after Windows types are available and no duplicate-definition link issues. Runtime signals include correct lookup for exact country-specific entries, fallback to empty-country entries, and no missing-key diagnostics for supported Windows timezone names.
