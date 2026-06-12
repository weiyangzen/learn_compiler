# Research: sources/pkgconf/libpkgconf/libpkgconf.h

## Purpose
`libpkgconf.h` is the main public umbrella header for libpkgconf. It declares core structs, flags, callbacks, macros, inline helpers, and exported function prototypes for package parsing, dependency solving, fragments, paths, variables, output, and parsing.

## Important APIs/data structures
Important types include `pkgconf_client_t`, `pkgconf_pkg_t`, `pkgconf_dependency_t`, `pkgconf_fragment_t`, `pkgconf_path_t`, `pkgconf_variable_t`, `pkgconf_license_t`, `pkgconf_output_t`, and `pkgconf_cross_personality_t`. It defines comparator enums, package/dependency/error flags, bytecode op formats, buffer helpers, list traversal macros, callback typedefs, and all `PKGCONF_API` declarations.

## Control flow
There is no standalone runtime control flow, but the declarations define the library's operational model: clients own global state; packages own fragment/dependency/variable/license lists; queues compile requests into virtual world packages; parsers dispatch by operand character; fragments and variables are evaluated through bytecode and buffers.

## Dependencies
It includes standard integer/I/O headers, `libpkgconf-api.h`, `iter.h`, and `bsdstubs.h`. Many declarations rely on `stdinc.h` definitions in implementation files but keep this public header mostly standard-C compatible.

## Integration points
All listed `.c` files include this header directly or indirectly. External consumers also include it to create clients, load `.pc` packages, solve queues, and render outputs.

## Risks
Because many structs are public and not opaque, ABI changes to field order or size are breaking. Inline buffer helpers assume initialized buffers. Flag interactions are numerous and easy to combine incorrectly without resolver tests.

## Test/build signals
Signals include public-header compile tests in C and C++, ABI/symbol checks, static/shared library builds, and integration tests that exercise each declared subsystem through only public APIs.
