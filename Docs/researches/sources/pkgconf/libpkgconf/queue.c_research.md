# Research: sources/pkgconf/libpkgconf/queue.c

## Purpose
`queue.c` turns user-requested package atoms into a solvable dependency problem, validates the graph, flattens the solution into a virtual world package, and provides legacy callback-based application.

## Important APIs/data structures
Exports include `pkgconf_queue_push`, `pkgconf_queue_push_dependency`, `pkgconf_queue_compile`, `pkgconf_queue_free`, `pkgconf_queue_solve`, `pkgconf_queue_apply`, `pkgconf_queue_validate`, and `pkgconf_solution_free`. `pkgconf_queue_t` stores a queued package expression and flags.

## Control flow
Push functions append raw package strings or formatted dependency strings to a queue. Compile parses each queue item into the virtual world's `required` list. Verification creates an initial virtual `user:request`, traverses it to resolve dependencies, flattens dependencies into the caller's world package, collects conflict rules, optionally revisits private dependencies to mark public ones, and checks conflicts unless skipped. `pkgconf_queue_solve` forces private searching while solving, then restores flags. `pkgconf_queue_apply` solves and passes the flattened world to a callback.

## Dependencies
It depends on dependency parsing/copy/free, package traversal and conflict walking from `pkg.c`, list helpers, package flags, and trace logging.

## Integration points
This is the recommended high-level path for clients that start with a list of requested packages. The resulting virtual world feeds `pkgconf_pkg_cflags` and `pkgconf_pkg_libs` style collection.

## Risks
The module temporarily mutates `client->flags`; every path must restore saved flags. Flattened dependency copies carry package refs and must be released through `pkgconf_solution_free` or `pkgconf_pkg_free` on virtual worlds. Depth `0` is normalized to unlimited.

## Test/build signals
Tests should cover empty queues, dependency strings with versions, max-depth handling, private/public marking, static/private merge flags, conflict detection, solve failure cleanup, legacy `pkgconf_queue_apply`, and repeated solve/free under sanitizers.
