# Research: sources/pkgconf/libpkgconf/dependency.c

## Purpose
`dependency.c` parses dependency expressions and manages `pkgconf_dependency_t` nodes used by package `Requires`, `Conflicts`, `Provides`, and resolver query lists.

## Important APIs/data structures
Important functions are `pkgconf_dependency_add`, `pkgconf_dependency_append`, `pkgconf_dependency_ref`, `pkgconf_dependency_unref`, `pkgconf_dependency_free`, `pkgconf_dependency_parse_str`, `pkgconf_dependency_parse`, and `pkgconf_dependency_copy`. `pkgconf_dependency_t` stores package atom, comparator, version, flags, owner client, refcount, matched package, parent, and diagnostic `why`.

## Control flow
Raw additions allocate a node, duplicate package/version slices, set comparator and flags, then pass through `add_or_replace_dependency_node`. Collision handling prefers uncolored dependencies when a same-package node exists with different flags, but keeps equally strong version constraints such as `foo > 1, foo < 3`. Parsing uses a small state machine over module name, operator, and version states; commas and whitespace are separators. `pkgconf_dependency_parse` first evaluates package variables with bytecode before parsing.

## Dependencies
The module relies on linked-list helpers, buffers, bytecode evaluation, comparator lookup from `pkg.c`, package ref/unref for matched packages, and trace logging.

## Integration points
`pkg.c` fills package dependency lists through these APIs. `queue.c` turns user requests into dependencies, and graph traversal later attaches `match` package references to these nodes.

## Risks
Refcount ownership is strict: `pkgconf_dependency_ref` and `unref` ignore mismatched owners. `pkgconf_dependency_add` assumes `pkgconf_dependency_addraw` succeeded before dereferencing `dep->owner`, so allocation failure paths are worth testing. Parser edge cases around malformed operators or empty substitutions can produce empty package atoms.

## Test/build signals
Target tests should cover comma/space separation, variable-expanded dependencies, all comparators, duplicate colored/uncolored collisions, copying matched dependencies, and freeing lists under sanitizers.
