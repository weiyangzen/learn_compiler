# Research: sources/newlib-cygwin/winsup/cygwin/mktemp.cc

## Purpose
`mktemp.cc` implements temporary file and directory name generation for Cygwin, adapted from FreeBSD and newlib. It provides the `mkstemp`, `mkdtemp`, `mkstemps`, `mkostemp`, `mkostemps`, and `mktemp` APIs on top of one internal generator.

## Important APIs/Data Structures
- Public C entry points: `mkstemp`, `mkdtemp`, `mkstemps`, `mkostemp`, `mkostemps`, and `mktemp`.
- `_gettemp(char *path, int *doopen, int domkdir, size_t suffixlen, int flags)` performs template replacement and collision handling.
- `padchar` is the 62-character alphabet used to replace trailing `X` template characters.
- Uses `stat`, `lstat`, `open`, and `mkdir` to validate directories and create objects.

## Control Flow
Wrappers pass mode-specific arguments to `_gettemp()`: file creation uses `doopen`, directory creation uses `domkdir`, suffix-aware variants pass `suffixlen`, and `mktemp` only checks that a generated name does not exist. `_gettemp()` rejects invalid file/directory combinations and templates shorter than the suffix. It walks backward before the suffix, replacing trailing `X` characters with random `padchar` entries from `arc4random()`, and requires at least six template characters. For file or directory creation, it validates the containing directory. It then loops attempting `open(O_CREAT | O_EXCL | O_RDWR | flags)`, `mkdir(0700)`, or `lstat` depending on mode. On `EEXIST`, it increments the generated characters through `padchar` as a base-62 counter until a free candidate is found or the namespace is exhausted.

## Dependencies
- `winsup.h` and `cygerrno.h` provide Cygwin runtime and errno helpers.
- `<fcntl.h>`, `<sys/stat.h>`, and `<unistd.h>` provide file APIs and mode constants.
- `arc4random()` supplies randomness for the initial candidate.
- POSIX-style `open`, `mkdir`, `stat`, and `lstat` are Cygwin implementations.

## Integration Points
- Implements standard libc temporary-name APIs for Cygwin programs.
- `mkostemp` and `mkostemps` preserve non-access-mode flags while forcing exclusive read/write creation.
- Directory validation integrates with Cygwin path and filesystem behavior through `stat`.

## Risks
- `mktemp` remains inherently race-prone because it only returns a currently unused name.
- The path buffer is modified in place; callers must provide mutable storage.
- The directory check only runs for creation modes, not for plain `mktemp`.
- On repeated collisions, deterministic base-62 incrementing can exhaust the candidate space.
- Suffix length is accepted as `size_t` internally but public `mkstemps` takes `int`; negative public values would convert to very large suffix lengths.

## Test/Build Signals
- Tests should cover valid templates, too few `X` characters, suffix handling, non-directory prefixes, existing-name collisions, and namespace exhaustion behavior.
- File creation tests should confirm `O_EXCL`, permissions `0600`, binary mode defaults, and flag filtering in `mkostemp`.
- Directory tests should confirm `mkdtemp` creates mode `0700`.
- Race-sensitive users should prefer `mkstemp`/`mkostemp` over `mktemp`.
