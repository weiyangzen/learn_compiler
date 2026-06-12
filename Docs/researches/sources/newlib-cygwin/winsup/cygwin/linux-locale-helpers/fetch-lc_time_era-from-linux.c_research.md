# Research: sources/newlib-cygwin/winsup/cygwin/linux-locale-helpers/fetch-lc_time_era-from-linux.c

## Purpose

This C helper generates `lc_era.h`, a table of LC_TIME era, alternate digit, and related date/time format data gathered from Linux locales.

## Important APIs/Data Structures

Important data is `struct lc_era_t`, which stores locale, date/time formats, era definitions, era-specific formats, and alternate digits. Functions include `xfrm_utf`, `xfrm_slist`, `read_locale_era`, `locale_cmp`, `create_list`, and `main`.

## Control Flow

`main` enumerates installed underscore locales without explicit codesets. `read_locale_era` switches to the `.utf8` variant, skips locales with neither `ERA` nor `ALT_DIGITS`, records standard and era date/time formats through `nl_langinfo`, converts strings and semicolon-list data into escaped wide-literal text, and adds Serbian compatibility aliases. `create_list` writes a generated header with glibc version/date metadata and sorted table rows.

## Dependencies

Dependencies are Linux glibc locale data, `_DATE_FMT`, `ERA`, `ERA_D_FMT`, `ERA_D_T_FMT`, `ERA_T_FMT`, `ALT_DIGITS`, `setlocale`, `mbstowcs`, `popen`, and `rpm`.

## Integration Points

This helper provides offline generated LC_TIME data used by Cygwin locale and date parsing/formatting code, including the era and alternate-digit paths seen in `strptime.cc`.

## Risks

Risks include fixed 512-entry storage, 4096-character conversion buffers, malloc ownership for generated list strings, missing UTF-8 locale variants, and host glibc data differences that change generated tables.

## Test/Build Signals

Build signals are successful generation of `lc_era.h` and compilation of consumers. Tests should run on a known Linux locale host, verify locales with era data are included, and compile code that consumes the generated wide-string fields.
