# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/registry.h

Purpose: Declares `reg_key`, a small RAII-style wrapper around Windows registry keys used by Cygwin internals for opening, creating, querying, and setting registry values.

Important APIs/data structures: `reg_key` stores a registry `HANDLE`, invalid-key `NTSTATUS`, and key creation disposition. Constructors accept top-level `HKEY` or an HKLM/HKCU-style boolean plus access mask and variadic path components. Methods include `build_reg`, `error`, `get_dword`, `get_string`, `set_dword`, `set_string`, `get_binary`, and `created`.

Control flow: Construction/build opens or creates a key from variadic path arguments. Query methods read typed values with defaults or buffers; set methods write values; `created()` reports whether a new key was made. The destructor releases the handle.

Dependencies: Relies on Windows registry types (`HKEY`, `REGSAM`, `HANDLE`, `DWORD`, `PCWSTR`, `PWCHAR`, `NTSTATUS`) and `va_list`.

Integration points: Cygwin configuration, user profile, security, mount, and environment code can use this wrapper instead of raw registry API calls.

Risks: Variadic path construction is type-sensitive and can fail silently if callers pass malformed arguments. Buffer sizes for strings/binary values must be correct. Destructor ownership means copying would be hazardous; the class does not expose copy support.

Test/build signals: Build should resolve registry types. Runtime signals include opening existing keys, creating new keys, reading default values, setting strings/dwords, binary length reporting, and handle cleanup on error paths.
