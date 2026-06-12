# Research: sources/yasm/configure.ac

## Purpose
`configure.ac` is the Autoconf entry point for the Yasm build. It defines package metadata, build options, compiler/library/header/function checks, gettext setup, generated configuration headers, Python feature detection, and final output files.

## Important APIs/Data Structures
Key Autoconf/Automake macros include `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AC_CONFIG_HEADER`, `AM_INIT_AUTOMAKE`, `AM_MAINTAINER_MODE`, `AC_ARG_ENABLE`, `AC_PROG_CPP`, `AC_PROG_CC_STDC`, `AC_CHECK_HEADERS`, `AC_CHECK_FUNCS`, `AM_GNU_GETTEXT`, `AX_CREATE_STDINT_H`, `AM_PATH_PYTHON`, `CYTHON_CHECK_VERSION`, and `AM_CHECK_PYTHON_HEADERS`. Important substituted variables include `ARCH`, `GCC`, `MORE_CFLAGS`, `CC_FOR_BUILD`, `CCLD_FOR_BUILD`, and `CPP_PROG`.

## Control Flow
The file validates user options, requires a standard C compiler, checks development tools such as `xmlto`, probes headers and functions, configures gettext, detects GNU libc, and forces `ARCH=x86`. Maintainer mode augments GCC warning flags. Debug, warning-as-error, profiling, and gcov flags mutate `MORE_CFLAGS`. Cross-build conditions choose separate build compilers and host preprocessors. Python support is optional or automatic, while Python bindings require Python, headers, and Cython.

## Dependencies
It depends on Autoconf 2.53, Automake 1.9.6, gettext macros, AX stdint generation, Cython/Python macros, and standard Unix build tools. It expects `YASM-VERSION-GEN.sh` and `YASM-VERSION-FILE` to provide package version text.

## Integration Points
Generated `configure` produces `config.h`, `Makefile`, and `po/Makefile.in`, feeding all Automake fragments in this subset. The `libyasm-stdint.h` generation affects public headers and plugin/frontends portability.

## Risks
The configuration stack is old and may require compatibility patches with modern Autoconf or Python environments. `ARCH=x86` is hard-coded, so architecture expansion needs build-system edits. Maintainer warning flags may break newer compilers when combined with `--enable-warnerror`.

## Test/Build Signals
Signals include successful `autoreconf`/`./configure`, correct `config.h` feature definitions, `make`, `make dist`, optional `BUILD_MAN`, and configure behavior for `--enable-python`, `--enable-python-bindings`, `--enable-debug`, `--enable-warnerror`, `--enable-profiling`, and `--enable-gcov`.
