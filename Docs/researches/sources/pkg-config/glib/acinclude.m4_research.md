# Research: sources/pkg-config/glib/acinclude.m4

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/glib/acinclude.m4`
Purpose: broader macro include file for GLib configure support; important symbols are probes like `AC_FUNC_VSNPRINTF_C99`, `AC_FUNC_SNPRINTF_C99`, `AC_FUNC_PRINTF_UNIX98`, XML catalog helpers, and portability/type macros (`bh_C_SIGNED`, `jm_AC_TYPE_LONG_LONG`, `gt_TYPE_LONGDOUBLE`, `jm_AC_TYPE_INTMAX_T`, etc.). Dependencies: Autoconf and included macro files (`acglib.m4`, libcharset/gettext macros); integration role is extending `glib/configure.ac` with many low-level feature tests. Risks/study notes: this is heavily legacy Autoconf code and directly influences ABI-sensitive typedef/format decisions.
