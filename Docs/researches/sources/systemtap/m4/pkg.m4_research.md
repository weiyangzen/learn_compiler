# Research: sources/systemtap/m4/pkg.m4

Source group: `group-007652-c9a9df3b0975`
Grouped report: `Docs/researches/groups/group-007652-c9a9df3b0975_research.md`

## `sources/systemtap/m4/pkg.m4`
Purpose: pkg-config integration macros (`PKG_PROG_PKG_CONFIG`, `PKG_CHECK_MODULES`, `PKG_CHECK_EXISTS`, `PKG_CHECK_VAR`, install-dir helpers). Important symbols: `PKG_CONFIG`, `${PREFIX}_CFLAGS`, `${PREFIX}_LIBS`, `_PKG_CONFIG`, `_PKG_SHORT_ERRORS_SUPPORTED`. Dependencies: external `pkg-config` tool and its environment variables. Integration role: generic configure-time discovery path for libraries not handled by the gettext/lib-link stack. Risks/study notes: first-call ordering matters because of `AC_REQUIRE`; failures can be user-environment rather than source issues.
