# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/string.h

Purpose: Extends the system string header with Cygwin-specific helpers and internal ASCII case-insensitive operations while preserving normal `<string.h>` inclusion.

Important APIs/data structures: The header includes the next `<string.h>`, remaps `strchrnul` to `cygwin_strchrnul`, and defines an inline implementation. Under `__INSIDE_CYGWIN__`, it declares `isalpha_array`, inline `ascii_strcasematch`/`ascii_strncasematch`, remaps `strcasecmp` and `strncasecmp` to Cygwin implementations, defines `strcasematch`/`strncasematch`, and declares `strlwr`/`strupr`. `strccpy` is declared for all C/C++ consumers.

Control flow: Inline case matching walks byte strings and compares either exact bytes or bytes transformed through `isalpha_array`. `strchrnul` walks to the requested character or terminating NUL.

Dependencies: Depends on the system string declarations and, internally, the `isalpha_array` case-folding table.

Integration points: Cygwin internal parsing, path matching, environment handling, and case-insensitive comparisons use these helpers to avoid locale-sensitive behavior where ASCII matching is intended.

Risks: Macro remapping can surprise code expecting system `strcasecmp` names. ASCII-only matching is intentionally not locale-aware; using it for user-visible collation would be wrong. `strchrnul` returns a non-const `char *` for a const input, matching common C API style but requiring care.

Test/build signals: Build should confirm `include_next` works and macro remaps do not recurse. Unit signals include `strchrnul`, ASCII case matches, bounded matches at `n == 0`, and `strccpy` delimiter handling.
