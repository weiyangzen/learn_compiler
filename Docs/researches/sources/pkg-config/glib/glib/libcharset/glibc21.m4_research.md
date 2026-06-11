# Research: sources/pkg-config/glib/glib/libcharset/glibc21.m4

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/libcharset/glibc21.m4`
Purpose: Autoconf macro to detect GNU libc 2.1 or newer.

- Important symbols: `AC_DEFUN([gl_GLIBC21], ...)`, cache variable `ac_cv_gnu_library_2_1`, substituted output `GLIBC21`.
- Detection method: preprocesses `<features.h>` and checks `__GNU_LIBRARY__`, `__GLIBC__`, and `__GLIBC_MINOR__`.
- Dependencies: `AC_CACHE_CHECK`, `AC_EGREP_CPP`, `AC_SUBST`.
- Integration role: makes glibc-version knowledge available to configure-time logic elsewhere; this file itself only sets the substitution variable.
- Risks: compile-time libc macro probing can be brittle on non-glibc libcs that expose partial compatibility headers.
- Study notes: no direct C source in this prompt consumes `GLIBC21`, so its downstream effect is outside the visible subset.
