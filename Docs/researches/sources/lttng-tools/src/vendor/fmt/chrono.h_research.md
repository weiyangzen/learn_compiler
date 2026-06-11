# Research: sources/lttng-tools/src/vendor/fmt/chrono.h

Source group: `group-007340-0deaf8b79f1f`
Grouped report: `Docs/researches/groups/group-007340-0deaf8b79f1f_research.md`

## `sources/lttng-tools/src/vendor/fmt/chrono.h`
Purpose: Adds `fmt` formatting support for `std::chrono` durations/time points and `std::tm`, including locale-aware and `strftime`-like chrono format strings.

Important symbols/configuration:
- Feature toggles: `FMT_USE_LOCAL_TIME`, `FMT_USE_UTC_TIME`, `FMT_USE_TZSET`, `FMT_SAFE_DURATION_CAST`.
- `safe_duration_cast` namespace implements overflow-aware duration conversions for integral/integral and float/float cases.
- Thread-safe-ish time conversion wrappers: `localtime`, `gmtime`.
- Formatting internals:
  - `parse_chrono_format` parses chrono/`put_time` directives.
  - `tm_writer` renders calendar/time fields, locale fallbacks, timezone fields, subseconds.
  - `chrono_formatter` renders durations using parsed directives or default unit formatting.
- Public formatter specializations for `weekday`, `day`, `month`, `year`, `year_month_day`, `std::chrono::duration`, `system_clock::time_point`, `local_time`, `utc_clock::time_point`, and `std::tm`.

Dependencies:
- Standard chrono, locale, time, ostream, algorithm, iterator.
- Built on `format.h`/`base.h` internals such as buffers, parse context, and generic format specs.

Integration role:
- Extends core fmt formatting into date/time domains while reusing the same parse and buffer infrastructure.
- Provides portability fallbacks for platforms lacking newer chrono calendar types or thread-safe time APIs.

Risks:
- Timezone/name support is platform- and libc-dependent; fallback branches differ between Windows, UCRT, and POSIX-like systems.
- Locale-sensitive encoding paths use deprecated `std::codecvt` facilities and multiple platform conditionals.
- Duration conversions can still fall back to regular `duration_cast` for mixed integer/float representations.
- `chrono_formatter` has many NaN/Inf branches for floating durations; behavior is defined here, not delegated to generic formatting.

Study notes:
- Two separate formatting models coexist:
  - `std::tm`/calendar-like types through `tm_writer`.
  - raw durations through `chrono_formatter`.
- The default `system_clock::time_point` formatter uses `"%F %T"` and handles subseconds manually.
- Much of the file is portability glue around otherwise standard chrono formatting.
