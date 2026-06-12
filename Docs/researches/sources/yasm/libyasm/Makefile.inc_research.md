# Research: sources/yasm/libyasm/Makefile.inc

## Purpose
This Automake fragment defines the libyasm static library source set, generated module registry build rules, and public header installation list.

## Important APIs/Data Structures
It appends many files to `libyasm_a_SOURCES`, adds generated `module.c` to `nodist_libyasm_a_SOURCES`, defines the `module.c` rule via `genmodule`, declares `genmodule` as a build helper, sets `modincludedir = $(includedir)/libyasm`, lists `modinclude_HEADERS`, and includes `libyasm/tests/Makefile.inc`.

## Control Flow
Automake reads the source/header lists, builds `genmodule` with `CC_FOR_BUILD`, generates `module.c` from `libyasm/module.in` and `Makefile`, compiles all library sources into `libyasm.a`, installs public headers, and includes test build rules.

## Dependencies
It depends on `genmodule.c`, `module.in`, `CC_FOR_BUILD`, `CCLD_FOR_BUILD`, all listed library source/header files, and the test include fragment.

## Integration Points
The generated `module.c` registers modules used by frontend calls such as `yasm_load_arch` and `yasm_load_objfmt`. Frontends link `libyasm.a` through their Automake fragments.

## Risks
Generated `module.c` depends on parsing the generated Makefile, so source-list changes must keep naming/module conventions intact. CMake has a separate `cmake-module.c` path, so module registration can diverge between build systems. Cross builds rely on correctly selecting build compiler variables for `genmodule`.

## Test/Build Signals
`make libyasm.a`, `make genmodule`, `make check`, and `make distcheck` validate the fragment. A good integration signal is that frontends can list and load expected modules after linking.
