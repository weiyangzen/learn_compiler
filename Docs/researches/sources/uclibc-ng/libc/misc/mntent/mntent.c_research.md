# Research: sources/uclibc-ng/libc/misc/mntent/mntent.c

## Purpose
`mntent.c` implements mount-table entry parsing, writing, option searching, and stream open/close helpers.

## Important APIs/Data Structures
- `getmntent_r(FILE *filep, struct mntent *mnt, char *buff, int bufsize)` parses one non-comment entry into caller storage.
- `getmntent(FILE *filep)` is the locked non-reentrant wrapper using a static buffer and static `struct mntent`.
- `addmntent(FILE *filep, const struct mntent *mnt)` appends a formatted entry.
- `hasmntopt(const struct mntent *mnt, const char *opt)` searches comma-separated options.
- `setmntent` wraps `fopen`; `endmntent` closes the stream and returns 1.
- `__UCLIBC_MUTEX_STATIC(mylock, PTHREAD_MUTEX_INITIALIZER)` serializes the static wrapper.

## Control Flow
`getmntent_r` skips comment and blank lines, tokenizes fields with `strtok_r` on whitespace, requires fsname/dir/type, defaults missing options to the empty string, and parses optional freq/passno with `atoi`. `getmntent` lazily allocates a static `BUFSIZ` buffer under a mutex and delegates to the reentrant parser. `addmntent` seeks to end and writes six fields. `hasmntopt` uses substring search with comma and `=` boundary checks. `setmntent` and `endmntent` simply open and close streams.

## Dependencies
- stdio APIs `fgets`, `fseek`, `fprintf`, `fopen`, `and fclose`.
- String APIs `strtok_r`, `strstr`, `strchr`, `strlen`, `and atoi`.
- `<mntent.h>` for `struct mntent`.
- uClibc mutex helpers from `<bits/uClibc_mutex.h>`.

## Integration Points
- Supports libc consumers reading fstab/mtab/proc mounts-style files.
- Hidden definitions for `getmntent_r`, `setmntent`, `and endmntent` support internal libc calls.
- Builds unconditionally through the mntent make rules.

## Risks
- `getmntent` aborts on static-buffer allocation failure rather than returning NULL.
- `getmntent_r` does not unescape mount fields, so escaped spaces or octal sequences are not handled here.
- The parser silently skips comments and blank lines but treats malformed partial lines as EOF-like NULL.
- `addmntent` does not escape fields before writing.
- `hasmntopt` substring matching must keep boundary checks correct to avoid false positives.

## Test/Build Signals
- Tests should parse valid entries, comments, blank lines, missing optional fields, malformed required fields, long lines with small buffers, concurrent `getmntent` calls, option search boundaries, and append formatting.
- Build should emit hidden definitions expected by libc.
- Runtime tests can compare parsing of `/proc/mounts`-style input.
