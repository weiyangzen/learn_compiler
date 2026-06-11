# Research: sources/pkg-config/glib/glib/gversion.c

Source group: `group-007629-30a8dd72752d`
Grouped report: `Docs/researches/groups/group-007629-30a8dd72752d_research.md`

## `sources/pkg-config/glib/glib/gversion.c`
Purpose: defines GLib runtime version globals and the runtime compatibility checker.

- Important symbols: exported constants `glib_major_version`, `glib_minor_version`, `glib_micro_version`, `glib_interface_age`, `glib_binary_age`; function `glib_check_version()`.
- Core logic: `glib_check_version()` compares requested major/minor/micro against compile-time `GLIB_*` macros, collapsing minor+micro into `100 * minor + micro` and using `GLIB_BINARY_AGE` to allow compatible older micro targets.
- Dependencies: `config.h`, `gversion.h`, and version macros produced elsewhere.
- Integration role: supports configure/build checks and runtime ABI sanity checks for consumers compiled against one GLib version and linked against another.
- Risks: compatibility policy is encoded in the `effective_micro` arithmetic; callers must understand that “too new” can mean the caller was built against a library version outside the current binary-compatibility window.
- Study notes: all exported version globals are initialized directly from header macros, so this file couples library binary metadata to the build-time configuration that produced it.
