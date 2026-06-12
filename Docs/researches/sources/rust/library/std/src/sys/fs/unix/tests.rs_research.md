# Research: sources/rust/library/std/src/sys/fs/unix/tests.rs

## Purpose
This test file verifies the custom debug formatting for Unix `FilePermissions`. It ensures modes render in octal and, for recognized file types, also in an `ls -l`-style symbolic permission string.

## Important APIs and Data Structures
- `test_debug_permissions` is the only test.
- It constructs `FilePermissions { mode }` values directly.
- Test cases cover directories, regular files, setuid, character devices, block devices, symlinks, FIFOs, empty permission sets, unknown file types, individual owner/group/other permission bits, setgid, and sticky directory behavior.

## Control Flow
The test iterates through expected string/mode pairs and compares `format!("{:?}", FilePermissions { mode })` with each expected string. Some cases OR permission bits with `libc::S_IFREG` or `libc::S_IFDIR` to validate type-sensitive display.

## Dependencies
The test depends on the Unix backend `FilePermissions` struct and libc mode constants such as `S_IRUSR`, `S_IWUSR`, `S_IXUSR`, `S_ISUID`, `S_ISGID`, `S_ISVTX`, `S_IFREG`, and `S_IFDIR`.

## Integration Points
It validates the `Mode` debug helper in `unix.rs`, which is used by both `FilePermissions` and other debug output surfaces. Stable debug formatting helps diagnostics and tests that inspect metadata displays.

## Risks
The test is formatting-specific and may need synchronized updates if debug output intentionally changes. It does not validate actual filesystem permission mutation, only formatting from raw mode bits.

## Test and Build Signals
Passing this test signals that symbolic permission formatting handles file type, setuid/setgid, and sticky-bit edge cases correctly. Build success also confirms libc constants are available for the active Unix test target.
