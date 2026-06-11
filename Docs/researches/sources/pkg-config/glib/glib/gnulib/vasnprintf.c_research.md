# Research: sources/pkg-config/glib/glib/gnulib/vasnprintf.c

Source group: `group-007618-d121e82f7dcd`
Grouped report: `Docs/researches/groups/group-007618-d121e82f7dcd_research.md`

## `sources/pkg-config/glib/glib/gnulib/vasnprintf.c`
Core formatter that combines parsed directives plus fetched `va_list` arguments into a dynamically sized output buffer. Flow is `printf_parse()` -> `printf_fetchargs()` -> per-directive emission, either handling `%n` specially or constructing a mini format string and delegating each conversion to system `snprintf`/`sprintf`; `ENSURE_ALLOCATION` manages output growth, and `print_long_long()` is a manual fallback when the platform lacks usable `long long` formatting. Heavy conditional compilation covers `HAVE_SNPRINTF`, wide chars/strings, `HAVE_INT64_AND_I64`, `HAVE_LONG_DOUBLE`, `HAVE_ALLOCA`, and broken `wcslen` cases. Risks/study notes: this file is portability-critical and dense; pay attention to temporary buffer size estimation, `%n` side effects, platform-dependent `snprintf` return handling, and the fact that many bad states end in `abort()` because parser/type invariants are assumed to hold.
