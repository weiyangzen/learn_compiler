# Research: sources/pkg-config/glib/glib/gdate.c

Source group: `group-007612-8c76a73ba55d`
Grouped report: `Docs/researches/groups/group-007612-8c76a73ba55d_research.md`

## `sources/pkg-config/glib/glib/gdate.c`
- Purpose: implements `GDate`, a compact day-level calendar type with conversion, arithmetic, parsing, comparison, and formatting.
- Representation: `GDate` caches both Julian-day and day/month/year forms and lazily materializes one from the other via `g_date_update_julian()` and `g_date_update_dmy()`. Static lookup tables `days_in_months` and `days_in_year` drive many calculations.
- API implementation highlights: constructors/validators, weekday/week-number computations, date arithmetic, leap-year logic, locale-sensitive parsing in `g_date_set_parse()`, and UTF-8-aware `g_date_strftime()`.
- Parsing subsystem: guarded by `g_date_global`; caches localized short/long month names, `dmy_order`, two-digit-year behavior, and locale-era adjustment; tokenization uses ASCII digit scanning plus UTF-8 casefold/normalization for month name matching.
- Formatting path: non-Windows uses `strftime()` in locale encoding with `g_locale_from_utf8()` / `g_locale_to_utf8()` around it; Windows has a large `win32_strftime_helper()` that synthesizes many date/time specifiers with Win32 locale APIs.
- Dependencies: `gconvert` for locale encoding bridges, UTF-8 utilities, thread locking, `time.h`, locale APIs, and Windows locale/time functions in the Win32 branch.
- Risks: `g_date_set_parse()` is intentionally heuristic and locale-dependent, not strict input validation; parser globals such as `using_twodigit_years` and `locale_era_adjust` are stateful and easy to mishandle across locale changes; time-related `strftime` specifiers are accepted by interface but semantically undefined because `GDate` has no real time component.
- Study notes: this code prioritizes portability and small-object efficiency over modern date/time rigor; the parsing/formatting paths are the most platform- and locale-sensitive parts.
