# Research: sources/valgrind/coregrind/pub_core_redir.h

## Purpose
Declares function replacement, wrapping, load notifications, IFUNC target registration, and required-symbol checks.

## Important APIs/Data Structures
Exports `VG_(redir_notify_new_DebugInfo)`, `VG_(redir_notify_delete_DebugInfo)`, `VG_(redir_initialise)`, `VG_(redir_add_ifunc_target)`, and `VG_(redir_do_lookup)`. Defines `VG_NOTIFY_ON_LOAD` naming macros and prefix constants.

## Control Flow
Initialization loads hardwired redirects. Debuginfo load/unload notifications update redirection tables. Before translation, `redir_do_lookup` decides whether an original client address should redirect to replacement or wrapper code.

## Dependencies
Includes `pub_tool_redir.h`, `pub_core_basics.h`, and `pub_core_debuginfo.h`.

## Integration Points
Ties together debuginfo symbol discovery, translation, function interception, malloc replacement/preload code, IFUNC resolution, and `--require-text-symbol` enforcement.

## Risks
Incorrect redirection can run wrong code or bypass wrappers. Z-encoded naming and notify-on-load prefixes must match preload symbols. Deleted debuginfo must remove stale redirects.

## Test/Build Signals
Tests should cover replacement lookup, wrapper flagging, IFUNC target updates, debuginfo unload cleanup, notify-on-load discovery, and required-symbol failures.
