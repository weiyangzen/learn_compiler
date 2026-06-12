# Research: sources/newlib-cygwin/config/plugins.m4

## Purpose

`plugins.m4` detects whether plugin support can be enabled and exposes the `--enable-plugins` configure option. It checks for dynamic loading headers and the `dlopen` library dependency.

## Important APIs and Data Structures

- `AC_PLUGINS` is the only macro.
- Variables include `maybe_plugins` and `plugins`.
- It checks `dlfcn.h` and `windows.h`.

## Control Flow

The macro starts with `maybe_plugins=no`, sets it to `yes` if either dynamic-loading-related header exists, and parses `--enable-plugins`. Explicit `--enable-plugins` errors if no dynamic-loading header was found. Without an explicit option, plugin support defaults to `maybe_plugins`. If plugins are enabled, it searches for `dlopen` in libc or `-ldl`.

## Dependencies

It depends on `AC_CHECK_HEADERS`, `AC_SEARCH_LIBS`, default include setup, `dlfcn.h`, `windows.h`, and the `dlopen` symbol on POSIX-style systems.

## Integration Points

`largefile.m4` requires this macro because plugin support affects Solaris large-file defaults. GCC/binutils configure scripts use the `plugins` variable and any added `-ldl` dependency when building plugin-capable tools.

## Risks

Header presence is used as a coarse proxy for dynamic loading support. Windows support is detected through `windows.h`, but the later `dlopen` search only runs when `plugins=yes`, which may be irrelevant or fail depending on the Windows compatibility layer. Explicit enablement intentionally fails fast on unsupported hosts.

## Test and Build Signals

Configure should set `plugins=yes` only when dynamic loading support is plausible or explicitly requested and valid. Plugin-enabled builds should link dynamic-loading calls successfully, often with `-ldl` on Unix-like hosts.
