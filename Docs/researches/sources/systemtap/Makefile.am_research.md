# Research: sources/systemtap/Makefile.am

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/systemtap/Makefile.am`
- Purpose: top-level Automake build script for the SystemTap subtree, defining binaries, scripts, feature gates, install rules, tests, packaging, and helper targets.
- Important symbols/configuration: feature-heavy conditionals such as `BUILD_TRANSLATOR`, `HAVE_NSS`, `BUILD_SERVER`, `HAVE_DYNINST`, `BUILD_CRASHMOD`; large `stap_SOURCES`; generated `git_version.h`; install hooks that rewrite scripts; test targets (`check-local`, `installcheck*`, `runcheck`); RPM/gcov/uprobes helpers.
- Dependencies/integration: builds many binaries (`stap`, `stapvirt`, signing/server tools), installs runtime/tapset assets, and coordinates subdirs `java`, `python`, `staprun`, `stapbpf`, etc.
- Risks/study notes: this file is effectively the SystemTap build graph; complexity is high and many behaviors are shell-scripted at install time (`sed -i` rewriting, recursive `find`/`install` loops), which is powerful but portability- and maintenance-sensitive.
