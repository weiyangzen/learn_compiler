# Research: sources/lttng-tools/src/common/utils.hpp

Source group: `group-007338-5d612378cd2a`
Grouped report: `Docs/researches/groups/group-007338-5d612378cd2a_research.md`

## `sources/lttng-tools/src/common/utils.hpp`
- Purpose: declarations for shared utility helpers plus a small header-only helper to atomically create/update “value files”.
- Important symbols/configuration: constants `KIBI_LOG2`/`MEBI_LOG2`/`GIBI_LOG2`; prototypes mirror `utils.cpp`; template `utils_create_value_file()` writes to `filepath.tmp` then renames into place, giving an atomic update pattern.
- Dependencies: common error/exception/string-view headers, `lttng-error.h`, and C++ stream/string/vector types.
- Integration role: central utility API consumed across the project; exposes both legacy C-style helpers and newer throwing C++ helpers.
- Risks: `utils_create_value_file()` uses `rename()` for atomic replacement but does not fsync the temp file or parent directory, so durability is weaker than strict crash-safe update semantics.
- Study notes: this header is useful for spotting which helpers are intended to be reused broadly; compare declarations against `utils.cpp` when auditing feature coverage and exception behavior.
