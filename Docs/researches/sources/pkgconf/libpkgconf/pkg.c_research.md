# Research: sources/pkgconf/libpkgconf/pkg.c

## Purpose
`pkg.c` is the high-level package parser and dependency graph resolver. It loads `.pc` files into `pkgconf_pkg_t`, resolves package names and virtual providers, validates dependency graphs, detects conflicts, and collects `CFLAGS`/`LIBS` fragments.

## Important APIs/data structures
Key APIs include `pkgconf_pkg_new_from_path`, `pkgconf_pkg_find`, `pkgconf_scan_all`, `pkgconf_pkg_ref`, `pkgconf_pkg_unref`, `pkgconf_pkg_free`, `pkgconf_pkg_verify_dependency`, `pkgconf_pkg_verify_graph`, `pkgconf_pkg_traverse`, `pkgconf_pkg_walk_conflicts_list`, `pkgconf_pkg_cflags`, `pkgconf_pkg_libs`, `pkgconf_pkg_get_comparator`, and `pkgconf_pkg_comparator_lookup_by_name`. `pkgconf_pkg_t` owns parsed scalar fields, variables, dependency lists, fragment lists, license/copyright lists, refcount, flags, serials, and ownership.

## Control flow
Package loading rejects non-`.pc` paths, opens the file, initializes pcfiledir, derives package ID, parses variables and fields through `parser.c`, validates required fields, and adds a self `Provides` dependency. Lookup checks direct filenames, cache, preloads, search directories, and `-uninstalled` variants. Dependency verification checks versions or scans all providers. Traversal uses serials to avoid revisits, reports missing/version/conflict errors, handles circular references, and walks public/shared/private lists according to flags. Fragment collection traverses the graph and copies cflags/libs with merge rules.

## Dependencies
This file integrates nearly every listed module: parser, path, tuple/variable bytecode, dependency, fragment, license, buffers, queue-facing traversal, audit/cache APIs declared in the main header, and client diagnostics.

## Integration points
`queue.c` builds synthetic world packages and calls traversal/verification. Client search path and cache state directly shape package lookup. Command front ends typically call package APIs to produce compiler/linker flags.

## Risks
This module has dense ownership logic: static/virtual/preloaded packages have special free behavior. Prefix redefinition and sysroot override depend on path heuristics. Circular dependency breaking mutates dependency lists. Provider version matching rules are complex and easy to regress.

## Test/build signals
High-value tests cover valid/invalid `.pc` parsing, duplicate fields, variable overrides from environment, prefix relocation, direct filename lookup, cache/preload behavior, uninstalled preference, provider matching, version mismatches, conflicts, circular dependencies, private/shared traversal, and cflags/libs output ordering.
