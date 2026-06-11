# Research: sources/lttng-tools/src/common/Makefile.am

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/common/Makefile.am`
- Defines the build structure for `src/common`, including internal static convenience libraries, conditional source inclusion, generated parser/lexer rules, and XML/schema distribution.
- Important configuration symbols are the many `noinst_LTLIBRARIES`, source lists like `libcommon_lgpl_la_SOURCES`, feature guards such as `IS_LINUX`, `HAVE_ELF_H`, `BUILD_LIB_*`, and generated-source rules for Flex/Bison. It also isolates `version-git.cpp` in `libversion-git.la` to reduce rebuild churn.
- Integration role is build orchestration for most reusable common code used by the CLI and libraries. Study points are the licensing split (`libcommon-lgpl` vs `libcommon-gpl`), generated parser failure stubs when tools are missing, and schema copying in out-of-tree builds.
