# Research: sources/pkg-config/parse.h

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/parse.h`
- Purpose: public parser interface for the local `pkg-config` implementation.
- Important symbols: `parse_package_file()`, `parse_module_list()`, `parse_package_variable()`.
- Dependencies: includes `pkg.h` for `Package`/GLib types.
- Integration role: boundary between parser implementation and higher-level package resolution code in `main.c`/`pkg.c`.
- Risks/study notes: header is minimal; parser behavior is also controlled by globals declared in `pkg.h` (`parse_strict`, `define_prefix`, etc.), so API surface is broader than the prototypes alone suggest.
