# Research: sources/lttng-tools/m4/ax_lib_socket_nsl.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_lib_socket_nsl.m4`
Purpose: discovers legacy socket/networking libraries. Symbols/config: `AX_LIB_SOCKET_NSL`, alias `LIB_SOCKET_NSL`. Depends on `AC_SEARCH_LIBS`/`AC_CHECK_LIB` for `gethostbyname` and `socket`. Integration role: smooths cross-platform networking linkage for older Unix variants. Risks/study notes: intentionally avoids unnecessary `-lnsl` because it can break some systems; ordering matters.
