# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/lc_era.h

## Purpose

`lc_era.h` provides generated `LC_TIME` era, alternative digit, and time/date format data for locales that need non-default calendar handling. The comment records generation from a Linux system using `glibc-2.33-20.fc34.x86_64` on 2021-10-29.

The file is focused on locales with era rules or alternate numeric forms, such as Japanese eras, Taiwanese Minguo years, Thai and Lao Buddhist-era offsets, Persian digits, Myanmar digits, and related locale-specific date formats.

## Important APIs/Data Structures

The core structure is:

```c++
struct lc_era_t
{
  const char    *locale;
  const wchar_t *date_fmt;
  const wchar_t *d_fmt;
  const wchar_t *d_t_fmt;
  const wchar_t *t_fmt;
  const wchar_t *t_fmt_ampm;
  const wchar_t *era;
  const wchar_t *era_d_fmt;
  const wchar_t *era_d_t_fmt;
  const wchar_t *era_t_fmt;
  const wchar_t *alt_digits;
};

static struct lc_era_t lc_era[] = { ... };
```

The format fields are wide string literals containing `strftime`-style directives and escaped Unicode code units. `era` strings use GLibc-style era descriptors. `alt_digits` stores semicolon-separated alternate digit representations.

The array is `static`, so including translation units get private copies rather than a shared external symbol.

## Control Flow

There is no local function control flow. Expected caller behavior is:

1. Match the active locale against `lc_era[].locale`.
2. Override or augment normal `LC_TIME` date/time formats from the matching row.
3. Parse the `era` descriptor when `%E` era formatting is requested.
4. Parse `alt_digits` when `%O` alternative numeric formatting is requested.

Empty wide strings are meaningful. They indicate that the locale has no override for that field, not that the row is invalid.

## Dependencies

The header depends on `wchar_t`, wide string literal support, and consumer code that understands GLibc-compatible date/time format directives and era descriptor syntax.

The file has no include guard. Its `static` array avoids link-time duplication, but repeated inclusion still duplicates storage in every translation unit.

The exact meaning of wide escape sequences depends on Cygwin's `wchar_t` encoding and width matching the intended Unicode values.

## Integration Points

This table integrates with Cygwin's locale initialization for `LC_TIME` and with time formatting routines that implement `%E` and `%O` format modifiers.

It also integrates with generated locale data in neighboring headers: locale names and default encodings must line up with the broader locale catalog so the right row is selected for the active locale.

## Risks

Era data is date-sensitive. Japanese era definitions, for example, can change when a new era begins; stale generated data can make `%EY` and related formats wrong.

The wide strings contain bidirectional marks, non-Latin digits, and escaped script characters. Any tool that rewrites string literals, changes escaping, or assumes ASCII content can corrupt behavior.

The `era` descriptor format is compact and parser-dependent. Caller bugs in splitting semicolon-separated fields, handling open-ended ranges, or applying offsets would surface as incorrect date output.

Because the table is `static`, accidental inclusion in many implementation files can increase binary size.

## Test/Build Signals

Compilation should validate that `wchar_t` literals and escaped values are accepted.

Runtime tests should format dates for representative locales: `ja_JP` around Japanese era boundaries, `th_TH` or `lo_LA` for Buddhist-era offsets, `cmn_TW` or `zh_TW` for Minguo-era output, and `fa_IR` or `az_IR` for alternate digits. Tests should include empty-field cases to confirm callers fall back correctly.
