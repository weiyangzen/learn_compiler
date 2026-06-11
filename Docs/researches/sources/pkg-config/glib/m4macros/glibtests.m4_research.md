# Research: sources/pkg-config/glib/m4macros/glibtests.m4

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/glib/m4macros/glibtests.m4`
- Purpose: small Autoconf helper for test-installation/build toggles.
- Important symbols/config: `GLIB_TESTS`; `--enable-installed-tests` sets `ENABLE_INSTALLED_TESTS`; `--enable-always-build-tests` sets `ENABLE_ALWAYS_BUILD_TESTS`; optional substitutions `installed_test_metadir` and `installed_testdir`.
- Dependencies: `AC_ARG_ENABLE`, `AM_CONDITIONAL`, `AC_SUBST`, `AC_PACKAGE_NAME`.
- Integration role: lets a build opt into shipping installed tests and/or always building tests during `make all`.
- Risks/study notes: shell comparison uses `==` rather than `=`, which is accepted by many shells but is less portable in pure POSIX `/bin/sh`.
