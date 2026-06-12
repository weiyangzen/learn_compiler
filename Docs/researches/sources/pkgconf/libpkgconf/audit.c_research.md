# Research: sources/pkgconf/libpkgconf/audit.c

## Purpose
`audit.c` implements audit log support for libpkgconf clients. It records package dependency decisions to a caller-provided `FILE *`, matching the `PKG_CONFIG_LOG` behavior exposed by the CLI.

## Important APIs and Data Structures
The public APIs are `pkgconf_audit_set_log()`, `pkgconf_audit_log()`, and `pkgconf_audit_log_dependency()`. The state is stored in `pkgconf_client_t.auditf`; this module does not own or close the file pointer.

## Control Flow
`pkgconf_audit_set_log()` assigns the log stream. `pkgconf_audit_log()` returns immediately if no audit stream is set, otherwise formats a variadic message through `pkgconf_output_file_vfmt()` and reports I/O failure with `pkgconf_error()`. `pkgconf_audit_log_dependency()` writes a dependency package ID, optional comparator/version constraint, and resolved package version.

## Dependencies
The file depends on libpkgconf public types, output helpers, package comparator formatting, and error reporting. It also uses `errno` for I/O diagnostics.

## Integration Points
`cli/main.c` opens the audit log file and calls `pkgconf_audit_set_log()` before running queries. Resolver code elsewhere can call these helpers to record dependency resolution events.

## Risks
I/O failure is reported but does not stop the operation; comments note that returning early may be desirable. The module assumes the caller keeps `auditf` valid for the client lifetime and closes it afterward. `pkgconf_audit_log_dependency()` assumes non-NULL package and dependency pointers.

## Test and Build Signals
Behavior checks should run pkgconf with `--log-file` or `PKG_CONFIG_LOG` and inspect emitted dependency lines. Tests should also cover no-log mode and unwritable or closed streams if fault injection is available.
