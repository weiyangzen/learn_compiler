# Research: sources/uclibc-ng/libc/misc/internals/tempname.c

## Purpose
`tempname.c` implements temporary pathname search and collision-resistant temporary file/directory name generation for libc internals.

## Important APIs/Data Structures
- `___path_search(tmpl, tmpl_len, dir, pfx)` chooses a directory and writes a `prefixXXXXXX` template.
- `__path_search` is macro-mapped in `tempname.h` to the four-argument implementation.
- `__gen_tempname(tmpl, kind, flags, suffixlen, mode)` replaces `XXXXXX` and optionally creates a file or directory.
- `kind values are __GT_FILE`, `__GT_BIGFILE`, `__GT_DIR`, `and __GT_NOCREATE`.
- `fillrand` reads `/dev/urandom` or nonblocking `/dev/random`; `brain_damaged_fillrand` is a time/pid fallback.
- `letters` contains 62 alphanumeric filename characters.

## Control Flow
`___path_search validates or chooses a temporary directory from the explicit dir`, `P_tmpdir`, `or /tmp`, `trims trailing slashes`, `clamps the prefix to five characters`, `checks buffer size`, `and writes dir/pfxXXXXXX. __gen_tempname validates that the template contains XXXXXX before any suffix`, `loops up to TMP_MAX`, fills six random characters, and either checks nonexistence, opens a new exclusive file, opens a large-file variant, or creates a directory. It restores the incoming errno on success and stops early on errors other than collisions.

## Dependencies
- Filesystem APIs `stat`, `open`, `open64`, `mkdir`, `read`, `close`, `and gettimeofday`.
- Constants `P_tmpdir`, `TMP_MAX`, `O_CREAT`, `O_EXCL`, and mode flags.
- The listed `tempname.h` declarations.
- Random device nodes `/dev/urandom` and `/dev/random`.

## Integration Points
- Used by higher-level temporary-file APIs such as mktemp/mkstemp/tmpfile families elsewhere in libc.
- Provides hidden internal symbols selected by the internals make rules.
- Supports large-file temporary creation via `__GT_BIGFILE`.

## Risks
- The fallback random generator is explicitly weak and can collide more easily under high concurrency.
- Support for `$TMPDIR` is disabled, so behavior differs from implementations that honor it.
- Template validation must avoid underflow when suffix length is invalid.
- Success restores the caller errno, which is intentional but can surprise tests expecting errno to reflect internal probes.
- The loop stops on non-`EEXIST` errors even if another candidate might avoid them.

## Test/Build Signals
- Tests should cover explicit directory, fallback to `P_tmpdir`/`/tmp`, nonexistent directories, short buffers, prefix truncation, suffix templates, each `kind`, collision retry, random-device failure fallback, and errno preservation on success.
- Build should expose hidden `___path_search` and `__gen_tempname` to internal libc users.
- Race tests should verify file creation uses `O_EXCL`.
