# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/environ.h

## Purpose

`environ.h` declares Cygwin environment initialization and conversion helpers. It manages translation between POSIX-style and Win32-style environment variables, especially path-like variables that require cached converted forms.

## Important APIs and Data Structures

- `environ_init(char **, int)` initializes the process environment.
- `win_env` describes a convertible variable with name, cached POSIX/native strings, conversion callbacks, an immediate-conversion flag, cache management, accessors, assignment, reset, and destructor.
- `getwinenv()` locates a convertible environment descriptor by name.
- `getwinenveq()` returns a Windows environment assignment by name and length.
- `build_env()` builds a Cygwin environment vector and optionally a Windows environment block for a new token.
- `win32env_to_cygenv()` converts a raw Windows environment block to Cygwin form.
- `ENV_CVT` is the conversion sentinel value.

## Control Flow

Startup calls `environ_init()` to import and normalize the inherited environment. When callers need a Win32 or POSIX form of a convertible variable, `getwinenv()` returns a `win_env` cache that can convert and store both representations. Process creation uses `build_env()` to produce the child Cygwin environment and optional Windows environment block, while native environment import uses `win32env_to_cygenv()`.

## Dependencies

The header depends on Windows wide-character environment blocks (`PWCHAR`), `HANDLE` for token-aware environment construction, path conversion callback signatures, and Cygwin environment/global state implemented elsewhere.

## Integration Points

It integrates process startup, spawn/exec, Windows token-based child creation, path conversion, and environment variables such as `PATH` and `HOME` that differ between POSIX and Win32 syntax.

## Risks

Incorrect conversion can break child process lookup paths, home directory resolution, or native program execution. Cached POSIX/native strings require clear ownership and reset behavior. Environment block construction must preserve ordering, termination, encoding, and token-specific variables.

## Test and Build Signals

Build signals include successful linkage of conversion callbacks and environment helpers. Runtime signals include correct PATH/HOME conversion, native child processes receiving valid Win32 blocks, Cygwin children receiving POSIX-form variables, correct behavior under alternate user tokens, and no stale cache values after environment changes.
