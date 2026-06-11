# Research: sources/lttng-modules/scripts/extra-version-patches.sh

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/scripts/extra-version-patches.sh`
Purpose: generates `include/generated/patches.h` containing `MODULE_INFO(extra_version_patch, ...)` lines from patch filenames. Important logic: enumerates `extra_version/patches`, sanitizes names with `sed`, writes sorted declarations to a temp file, and replaces the generated header only on content change. Dependencies/integration: build metadata generator that feeds module ELF notes/macros via generated header. Risks/study notes: filename sanitization is lossy, `find -printf` is GNU-specific, and patch ordering is reverse sort.
