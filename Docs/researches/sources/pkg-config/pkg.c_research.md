# Research: sources/pkg-config/pkg.c

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/pkg.c`
- Purpose: core package database, search path handling, dependency loading, version/conflict verification, flag merging, variable lookup, and package listing.
- Important symbols: global state `packages`, `globals`, `search_dirs`; behavior toggles `disable_uninstalled`, `ignore_requires`, `ignore_requires_private`, `ignore_private_libs`; package lookup pipeline `package_init()`, `internal_get_package()`, `get_package()`, `get_package_quiet()`; verification routine `verify_package()`; flag flattening via `recursive_fill_list()`, `merge_flag_lists()`, `packages_get_flags()`; variable helpers `define_global_variable()`, `package_get_var()`, `packages_get_var()`.
- Dependencies: `parse.h`, `rpmvercmp.h`, GLib collections, environment variables for system include/library path filtering.
- Integration role: this is the main engine behind `main.c`; it turns parsed package metadata into resolved dependency graphs and output strings.
- Risks/study notes: heavy use of mutable globals makes behavior order-dependent; `internal_get_package()` exits on missing required deps/conflicts instead of propagating errors; duplicate stripping is only consecutive, so correctness depends on prior package ordering; system `-I/-L` elision consults environment and may change observable output significantly.
