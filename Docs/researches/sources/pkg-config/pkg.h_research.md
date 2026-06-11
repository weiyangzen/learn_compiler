# Research: sources/pkg-config/pkg.h

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/pkg.h`
- Purpose: central data model and API declarations for the local `pkg-config` implementation.
- Important symbols: `FlagType` bitmask (`LIBS_l`, `LIBS_L`, `LIBS_OTHER`, `CFLAGS_I`, `CFLAGS_OTHER`), `ComparisonType`, structs `Flag`, `RequiredVersion`, `Package`; extern globals `disable_uninstalled`, `pcsysrootdir`, `pkg_config_pc_path`, `parse_strict`, `define_prefix`, `prefix_variable`, and Windows `msvc_syntax`.
- Dependencies: GLib base headers.
- Integration role: shared contract between `main.c`, `parse.c`, `pkg.c`, and version-compare code.
- Risks/study notes: `Package` mixes raw parsed fields, resolved dependency links, verification caches, and output-order metadata; several behaviors depend on external mutation of exposed globals rather than explicit function parameters.
