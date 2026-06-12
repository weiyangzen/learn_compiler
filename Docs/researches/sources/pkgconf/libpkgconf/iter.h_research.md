# Research: sources/pkgconf/libpkgconf/iter.h

## Purpose
`iter.h` provides libpkgconf's small intrusive doubly linked-list primitive. Most library objects embed `pkgconf_node_t` directly and are organized through `pkgconf_list_t`.

## Important APIs/data structures
The file defines `pkgconf_node_t` with `prev`, `next`, and `data`, plus `pkgconf_list_t` with `head`, `tail`, and `length`. Inline helpers are `pkgconf_list_zero`, `pkgconf_node_insert`, `pkgconf_node_insert_tail`, and `pkgconf_node_delete`; `PKGCONF_LIST_INITIALIZER` initializes empty static or stack lists.

## Control flow
Insertion at the head or tail sets node data, initializes head/tail when the list is empty, otherwise patches neighboring links and increments length. Deletion decrements length and rewires adjacent nodes or list endpoints.

## Dependencies
This header only needs `size_t` already available through includers. It exposes C++ guards but otherwise has no external dependencies.

## Integration points
`libpkgconf.h` includes `iter.h` and adds traversal macros. Package, dependency, fragment, path, variable, license, queue, preload, and buffer-set objects all embed nodes managed by these helpers.

## Risks
The helpers do not clear removed node pointers, validate membership, or guard against double deletion. Because the list is intrusive, object lifetime and node lifetime are inseparable; callers must not insert one embedded node into multiple lists at once.

## Test/build signals
Unit checks should cover empty-list insertion, head/tail insertion order, deletion of only/head/tail/middle nodes, length updates, and safe traversal patterns in callers. Static analysis can catch double-delete and use-after-free risks in object-specific free routines.
