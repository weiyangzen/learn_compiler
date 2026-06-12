# Research: sources/valgrind/include/Makefile.am

## Purpose
This Automake file declares the public Valgrind tool headers installed under `$(includedir)/valgrind`. It is the install manifest for the C API surface available to Valgrind tools and clients.

## Important APIs/Data Structures
The central variable is `nobase_pkginclude_HEADERS`, which preserves subdirectory structure such as `vki/` on installation. The list includes core `pub_tool_*` headers, `valgrind.h`, OS-specific `vki` headers, syscall number headers, Xen headers, and Linux feature headers.

## Control Flow
There is no procedural control flow. Automake consumes the header list and installs every listed file while preserving relative paths because the `nobase_` prefix is used.

## Dependencies
It depends on Automake's install rules and on the listed header files existing in the include tree.

## Integration Points
Any tool built against Valgrind's installed headers depends on this manifest. Adding a new public header requires listing it here, and removing one can break external tool builds.

## Risks
Missing headers in this list are not installed even if they exist in the source tree. Incorrect `nobase` paths can flatten or misplace `vki/` headers and break include directives.

## Test/Build Signals
Distribution and install checks should confirm all listed headers exist and install into the expected `valgrind/` include layout.
