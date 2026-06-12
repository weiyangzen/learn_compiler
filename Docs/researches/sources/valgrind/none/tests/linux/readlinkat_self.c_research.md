# Research: sources/valgrind/none/tests/linux/readlinkat_self.c

## Purpose
This test validates `readlinkat()` handling for `/proc/self/exe`, including absolute-path behavior with arbitrary directory fds, small-buffer truncation, and bad output buffer error handling.

## Important APIs/data structures
It uses `PATH_MAX` buffers, `readlinkat()`, `realpath()`, `strcmp()`, `strncmp()`, `memset()`, `assert()`, and `errno`. It includes `../../config.h`, though the source calls `readlinkat()` unconditionally.

## Control flow
`main()` reads `/proc/self/exe` with fd 99 into a full buffer, optionally prints the result, resolves `argv[0]`, and asserts equality. It then repeats with a 10-byte read into an 11-byte buffer prefilled with `#`, asserting truncation without NUL overwrite. Finally it calls `readlinkat()` with output pointer `(char*)1`, expecting `-1` and `EFAULT`.

## Dependencies
The test depends on Linux procfs, `readlinkat()`, and a valid `argv[0]` resolvable by `realpath()`. It relies on absolute path semantics where the directory fd is ignored for absolute paths.

## Integration points
This targets Valgrind's wrapper for `readlinkat()` and its special handling of `/proc/self/exe`. It also checks addressability validation for the user buffer.

## Risks
`realpath(argv[0], resolved)` return value is not checked before comparing, so unusual invocation paths can make assertions unreliable. The invalid buffer test is intentionally fault-adjacent.

## Test/build signals
Build requires POSIX path APIs and `readlinkat()`. Runtime success is silent unless an argument is passed; all assertions must pass, including the `EFAULT` check.
