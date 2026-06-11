# Research: sources/pkg-config/glib/m4macros/gsettings.m4

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/glib/m4macros/gsettings.m4`
- Purpose: Autoconf/Automake macro that wires GSettings schema validation, installation, uninstall, and optional enum XML generation.
- Important symbols: `GLIB_GSETTINGS`; substitution vars `GSETTINGS_DISABLE_SCHEMAS_COMPILE`, `gsettingsschemadir`, `GLIB_COMPILE_SCHEMAS`, `GSETTINGS_RULES`; helper `_GSETTINGS_SUBST`.
- Dependencies: `PKG_PROG_PKG_CONFIG([0.16])`, `glib-compile-schemas`, `glib-mkenums`, Automake variables/rules.
- Integration role: injects reusable Makefile rules for `.gschema.xml` validation and install-time `gschemas.compiled` regeneration, including cross-build fallback to `AC_PATH_PROG`.
- Risks/study notes: install rule suppresses compilation when `DESTDIR` is set or schemas compilation is disabled; generated rule blob is shell-heavy and sensitive to consumer Makefile variable naming (`gsettings_SCHEMAS`, `gsettings_ENUM_NAMESPACE`, `gsettings_ENUM_FILES`).
