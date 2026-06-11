# Research: sources/lttng-tools/m4/ax_check_gnu_make.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_check_gnu_make.m4`
Purpose: finds a GNU `make` implementation and exposes makefile conditionals. Symbols/config: `_cv_gnu_make_command`, `ax_cv_gnu_make_command`, `ax_check_gnu_make_version`, `ifGNUmake`, `ifnGNUmake`. Depends on `AC_PROG_AWK`, shell loop over `MAKE/make/gmake/gnumake`, and `make --version`. Integration role: enables GNU-make-only rules in generated makefiles. Risks/study notes: version extraction assumes the last whitespace field is the version; behavior depends on vendor `make --version` output format.
