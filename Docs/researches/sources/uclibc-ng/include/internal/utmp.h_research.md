# Research: sources/uclibc-ng/include/internal/utmp.h

## Purpose
`internal/utmp.h` maps shared utmp/utmpx implementation names onto either the `utmpx` or `utmp` API family depending on uClibc configuration. It is an internal aliasing header for login accounting support.

## Important APIs/data structures
The header defines macro aliases for operations such as `set`, `get`, `end`, `getid`, `getline`, `putline`, `name`, `and updw`, `plus unlocked internal variants. UT aliases the selected record type (utmpx or utmp)`, `and __DEFAULT_PATH_UTMP is set to _PATH_UTMPX or _PATH_UTMP. The other(n,a) macro becomes strong_alias_untyped(n,a)` when both utmpx and utmp are available and non-X aliases should be emitted.

## Control flow
The preprocessor chooses one of three paths: prefer utmpx when both utmpx and utmp are enabled or when utmp is absent; use utmp when only utmp is enabled; otherwise emit a build error. A special `IS_IN_libutil` block remaps selected POSIX utmp names to utmpx implementations when appropriate.

## Dependencies
It includes `<utmpx.h> and <utmp.h>. It depends on configuration macros __UCLIBC_HAS_UTMPX__`, `__UCLIBC_HAS_UTMP__`, `and build-context macro IS_IN_libutil`, `plus alias machinery such as strong_alias_untyped`.

## Integration points
The shared implementation files for utmp and utmpx can include this header to compile once against the selected API family. It also coordinates libutil compatibility aliases.

## Risks
The macro aliases use common words such as `set`, `get`, `end`, `and getline`, `so this header should stay confined to implementation files. Incorrect configuration could expose the wrong path or duplicate aliases. The getline` macro can conflict with stdio-style names if included broadly.

## Test/build signals
Build tests should compile configurations with both utmp and utmpx, utmpx-only, and utmp-only. Symbol tests should verify the intended aliases exist, default paths match the selected format, and libutil remapping links correctly.
