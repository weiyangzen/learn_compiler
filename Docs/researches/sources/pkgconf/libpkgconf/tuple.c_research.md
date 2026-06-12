# Research: sources/pkgconf/libpkgconf/tuple.c

## Purpose
`tuple.c` provides the older key-value tuple API used for `.pc` variables, implemented as wrappers around the newer bytecode-backed `pkgconf_variable_t` model.

## Important APIs/data structures
Exports include `pkgconf_tuple_add_global`, `pkgconf_tuple_find_global`, `pkgconf_tuple_free_global`, `pkgconf_tuple_define_global`, `pkgconf_tuple_add`, `pkgconf_tuple_find`, `pkgconf_tuple_free_entry`, and `pkgconf_tuple_free`. `pkgconf_tuple_t` is typedefed to `pkgconf_variable_t` in `libpkgconf.h`.

## Control flow
Global helpers operate on `client->global_vars`. `pkgconf_tuple_define_global` parses `key=value` and marks the variable as override. `pkgconf_tuple_add` dequotes values, obtains or creates a variable node, compiles parsed values to bytecode, or emits literal text for non-parsed values. Self-references such as `var=${var}/foo` are rewritten against the previous bytecode. Find functions evaluate variables into the client's scratch buffer and return its string.

## Dependencies
The module depends on variable list operations, bytecode compile/evaluate/rewrite helpers, buffers, list helpers, and client scratch storage.

## Integration points
`pkg.c` adds `.pc` variable assignments through this API, and `client.c` sets global `pc_sysrootdir` and `pc_top_builddir` tuples. Fragment, dependency, and license parsing later evaluate these variables through bytecode.

## Risks
Returned strings from find functions are backed by `client->_scratch_buffer` and are overwritten by the next lookup. Dequote behavior removes matching quote characters broadly. Override flag semantics depend on callers respecting `PKGCONF_PKG_TUPLEF_OVERRIDE`.

## Test/build signals
Tests should cover global and package variables, quoted/dequoted values, literal vs parsed insertion, self-reference rewrite, overrides, missing keys, scratch-buffer lifetime, and tuple list cleanup under sanitizers.
