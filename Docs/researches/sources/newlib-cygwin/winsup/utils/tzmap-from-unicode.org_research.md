# Research: sources/newlib-cygwin/winsup/utils/tzmap-from-unicode.org

## Purpose

`tzmap-from-unicode.org` is a shell generator for `tzmap.h`. It fetches Unicode CLDR `windowsZones.xml`, extracts mappings from Windows timezone key names and ISO country codes to IANA/POSIX timezone IDs, adds Cygwin-specific manual entries, sorts them, and prints a C initializer.

## Important APIs and Data Structures

- `ZONES_FILE` points at the CLDR `windowsZones.xml` source.
- The generated structure has `PCWSTR win_tzkey`, `PCWSTR country`, and `PCWSTR posix_tzid` fields.
- `wget`, `sed`, and `LC_ALL=C sort -d` perform download, extraction, normalization, and ordering.
- Manual `echo` lines add deprecated or missing Windows timezone combinations.

## Control Flow

The script prints a generated-file comment, prints the structure declaration, streams the CLDR XML through `sed`, appends manual mappings inside the same pipeline block, sorts all initializer lines, and finally closes the array.

## Dependencies

It depends on network access to the Unicode CLDR GitHub mirror, POSIX shell, `wget`, `sed`, and `sort`. The output is consumed by `tzset.c` through `tzmap.h`.

## Integration Points

The script is intended to be run by a Makefile rule such as `make tzmap`. It is the data refresh path for Cygwin's Windows-to-POSIX timezone conversion utility.

## Risks

Remote CLDR format changes can break the `sed` extraction silently. The generated comment says `tzget.c` in one line even though the consumer is `tzset.c`, which can confuse maintainers. Manual mappings must be revisited as Windows and CLDR timezone data evolve.

## Test and Build Signals

Build signals include successful regeneration of syntactically valid `tzmap.h`. Data-quality signals include stable sorted output, retention of manual fallback zones, and `tzset` resolving current Windows timezone keys for country-specific and fallback entries.
