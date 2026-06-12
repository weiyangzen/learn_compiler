# Research: sources/uclibc-ng/utils/chroot_realpath.c

## Purpose
Resolves a path as if it were inside a chroot root, without requiring the process to actually chroot first.

## Important APIs/Data Structures
- Public function: `char *chroot_realpath(const char *root, const char *path, char resolved_path[])`.
- Uses fixed `PATH_MAX` buffers and `MAX_READLINKS` loop protection.

## Control Flow
If `root` is empty or `/`, it copies `path` unchanged. Otherwise it prefixes the root, normalizes slash-separated components, handles `.` and `..` without escaping above the chroot root, follows intermediate symlinks via `readlink()`, rewrites remaining input for symlink targets, strips trailing slash, and copies the result to `resolved_path`.

## Dependencies
Depends on `porting.h` for path, errno, string, and readlink declarations.

## Integration Points
Used by `ldconfig.c` to resolve library paths, symlinks, config files, and cache files while supporting the `-r root` option.

## Risks
The final path component is intentionally not followed as a symlink. Fixed buffers and string copies require careful length checks; some copies assume prior checks are sufficient. On readlink errors other than `EINVAL`, it copies the partial path to `resolved_path` and returns NULL. Race conditions remain between resolution and later filesystem operations.

## Test/Build Signals
Tests should cover empty/root chroot, absolute and relative paths, duplicate slashes, `.`/`..`, symlink chains, symlink loops, too-long paths, and final-component symlink behavior.
