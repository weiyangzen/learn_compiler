# Research: sources/newlib-cygwin/config/lead-dot.m4

## Purpose

`lead-dot.m4` detects whether the filesystem supports names beginning with a dot. Automake-style build machinery uses this to choose hidden-file prefixes on systems such as MS-DOS that lack leading-dot support.

## Important APIs and Data Structures

- `AM_SET_LEADING_DOT` is the sole macro.
- `am__leading_dot` is substituted as either `.` or `_`.

## Control Flow

The macro removes any stale `.tst`, attempts to create `.tst`, and sets `am__leading_dot=.` if the directory exists afterward. Otherwise it uses `_`. It cleans up the temporary directory and substitutes the result.

## Dependencies

It depends on basic shell commands `rm`, `mkdir`, `test`, and `rmdir`, plus the build filesystem semantics.

## Integration Points

Generated Makefiles can use `@am__leading_dot@` when naming dependency files or other normally hidden build artifacts.

## Risks

The test is filesystem-local to the configure/build directory; a later build step writing to another filesystem could have different semantics. Permission or cleanup problems around `.tst` could skew the result.

## Test and Build Signals

Configure should substitute `am__leading_dot`. Build artifacts using that prefix should be created and cleaned correctly on both Unix-like and legacy non-leading-dot filesystems.
