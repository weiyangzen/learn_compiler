# Research: sources/pkgconf/libpkgconf/cache.c

## Purpose
`cache.c` implements the per-client package object cache used to avoid loading duplicate package objects during dependency resolution.

## Important APIs and Data Structures
The cache lives in `pkgconf_client_t.cache_table` and `pkgconf_client_t.cache_count`. It is a sorted array of `pkgconf_pkg_t *`, ordered by package ID for `bsearch()`. Public APIs are `pkgconf_cache_lookup()`, `pkgconf_cache_add()`, `pkgconf_cache_remove()`, and `pkgconf_cache_free()`.

## Control Flow
Lookup bsearches by ID and returns a referenced package on hit. Add increments the package reference count, marks it cached, grows the table with `pkgconf_reallocarray()`, appends the package, and sorts. Remove checks cached state, bsearches by ID, clears the cached flag, unreferences the package, nulls the slot, sorts NULLs to the end, validates the last slot is NULL, shrinks or frees the table, and decrements the count. Free repeatedly removes the first cache entry until empty.

## Dependencies
The module depends on libpkgconf package reference counting, client fields, trace logging, `pkgconf_reallocarray()`, `qsort()`, `bsearch()`, and `assert.h`/`abort()` for invariant failure.

## Integration Points
Package loading and resolution use this cache unless disabled by client flags. Cached packages must be removed when freed, and cache hits must be unreferenced by callers when no longer needed.

## Risks
`pkgconf_cache_add()` assigns `pkgconf_reallocarray()` directly to `cache_table`; allocation failure loses the old table and then writes through NULL. Duplicate package IDs are not explicitly rejected, which can make bsearch/remove behavior ambiguous. The cache is documented as client-bound and not thread-safe. Remove aborts if sort/null placement invariants fail.

## Test and Build Signals
Tests should add, lookup, unref, remove, and free cache entries; cover empty cache lookup/remove; verify reference counts; and test multiple IDs sorted order. Fault-injection tests should target table growth and shrink allocation failures.
