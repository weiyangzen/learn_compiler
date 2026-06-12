# Research: sources/pkgconf/cli/main.c

## Purpose
`cli/main.c` is the primary pkgconf executable entry point. It parses user options and environment-driven defaults, initializes `pkgconf_cli_state_t`, configures the libpkgconf client, and delegates query execution to `pkgconf_cli_run()`.

## Important APIs and Data Structures
The file uses `pkgconf_cli_state_t` from `core.h`, a stack `pkgconf_list_t dir_list` for `--with-path`, and a `struct pkg_option` table covering core pkg-config-compatible options plus pkgconf-specific extensions. Local helpers include `environ_lookup_handler()`, `error_handler()`, `relocate_path()`, `deduce_personality()`, `version()`, `about()`, and `usage()`.

## Control Flow
`main()` first calls `pkgconf_pledge()`, applies Windows binary stream mode, and defines the full option table. It optionally installs an early trace handler, parses options with `pkg_getopt_long_only()`, records arguments or immediate side effects such as global tuple definitions, and handles `--relocate` as an early exit. It selects a personality either from `--personality`, executable-prefix deduction, or the default.

After `pkgconf_client_init()`, it applies environment defaults for MSVC syntax, maximum traversal depth, error silence/printing, relocation, warnings, tracing, extra search paths, and audit logging. `--about`, `--version`, and `--help` exit before full query execution. Otherwise it opens the audit log if requested, applies system cflags/libs environment overrides, and calls `pkgconf_cli_run()`.

## Dependencies
The file depends on libpkgconf client initialization, cross-personality lookup, tuple definition, path list management, audit logging, path relocation, output, and BSD security wrappers. It depends on local `getopt_long` and `core` APIs, plus generated configuration values.

## Integration Points
This is the only source that maps user-facing option names to `PKG_*` flag bits and state fields. It must remain synchronized with `usage()` text and `core.c` dispatch. It also exposes environment compatibility points such as `PKG_CONFIG_LOG`, `PKG_CONFIG_DEBUG_SPEW`, `PKG_CONFIG_ALLOW_SYSTEM_CFLAGS`, `PKG_CONFIG_ALLOW_SYSTEM_LIBS`, and `PKG_CONFIG_MAXIMUM_TRAVERSE_DEPTH`.

## Risks
The option table is large and uses numeric return codes for argument-bearing options, so adding options can collide if not managed carefully. `pkgconf_tuple_define_global()` is called before full client initialization, relying on the embedded client preserving settings through init. Audit log open failures are not explicitly checked after `fopen()`, so later audit writes may silently do nothing or fail through error handlers. `deduce_personality()` depends on executable naming conventions.

## Test and Build Signals
Smoke tests should cover `--help`, `--version`, `--about`, `--relocate`, `--personality`, `--with-path`, `--log-file`, `--define-variable`, and regular `--cflags`/`--libs` queries. Environment-driven tests should verify traversal depth, debug spew, MSVC syntax, relocation flags, and system include/lib filtering.
