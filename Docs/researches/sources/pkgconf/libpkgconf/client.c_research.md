# Research: sources/pkgconf/libpkgconf/client.c

## Purpose
`client.c` owns the lifecycle and mutable runtime state of `pkgconf_client_t`. It initializes search paths, system include/library filters, global tuples, handlers, preloaded packages, output routing, and resolver flags for one isolated libpkgconf client instance.

## Important APIs/data structures
Key APIs include `pkgconf_client_init`, `pkgconf_client_new`, `pkgconf_client_deinit`, `pkgconf_client_free`, `pkgconf_client_dir_list_build`, `pkgconf_client_set_sysroot_dir`, `pkgconf_client_set_buildroot_dir`, handler setters/getters, preload helpers, and `pkgconf_client_getenv`. The central data structure is `pkgconf_client_t`, declared in `libpkgconf.h`, with `pkgconf_list_t` fields for paths, filters, globals, and preloads.

## Control flow
Initialization stores callback pointers, installs default error/warn/trace/unveil handlers, sets sysroot/buildroot/prefix tuples, builds filter paths from personality defaults or environment overrides, and assigns the default output object. Directory-list construction first consumes `PKG_CONFIG_PATH`, then appends registry/default/libdir paths unless `PKGCONF_PKG_PKGF_ENV_ONLY` is set. Deinitialization unreferences preloaded packages, frees owned strings and lists, releases global tuples/cache/scratch buffer, and zeroes the client.

## Dependencies
This file depends on path handling (`pkgconf_path_*`), tuple globals, package refs/unrefs, cache cleanup, output defaults, buffers, environment lookup, and trace macros.

## Integration points
All major resolver modules receive `pkgconf_client_t`; this module therefore supplies their shared policy: flags, sysroot behavior, filtering paths, diagnostics, preloaded packages, and custom environment lookup.

## Risks
The client object is documented as not thread-safe. Handler setters assume initialized storage; `pkgconf_client_init` conditionally reads existing handler fields on a caller-provided struct, so callers should zero stack instances first. Ownership of preloaded packages is refcount-sensitive.

## Test/build signals
Useful checks are client creation/deinit under ASan, environment-only path building, custom environment lookup, default handler behavior, preload refcount release, and sysroot/buildroot tuple updates. Windows-specific path registry branches require a Windows build.
