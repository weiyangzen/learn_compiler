# Research: sources/llvm-project/polly/lib/External/isl/interface/configure.ac

## Purpose

`interface/configure.ac` defines the Autotools configuration entry point for the `isl-interface` helper program that extracts isl's annotated C API and generates bindings. It configures compiler selection, C++ standard support, libtool behavior, Clang detection, generated config headers, and the `Makefile`.

## Important APIs and Data Structures

- Autoconf/Automake macros include `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AC_CONFIG_MACRO_DIR`, `AM_INIT_AUTOMAKE`, and optional `AM_SILENT_RULES`.
- Compiler setup uses `AC_PROG_CXX`, `AX_PROG_CXX_FOR_BUILD`, and then assigns `CXX`, `CXXCPP`, `EXEEXT`, and `OBJEXT` from build-compiler variables.
- C++ language and library setup uses `AX_CXX_COMPILE_STDCXX_11_NO_OVERRIDE`, `AC_DISABLE_SHARED`, and `LT_INIT`.
- Clang integration uses `AX_DETECT_CLANG`, substitutes `CONFIG_STATUS_DEPENDENCIES` from `LLVM_CONFIG`, and emits `isl_config.h` plus `include/isl-interface/config.h`.

## Control Flow

The configure script initializes the package, discovers a build-side C++ compiler, forces the interface extractor to be built for the build machine rather than the host, checks for C++11 support, initializes static libtool behavior, detects Clang/LLVM details, configures headers and `Makefile`, then emits generated files through `AC_OUTPUT`.

## Dependencies

It depends on Autoconf, Automake, Libtool, local macros in `../m4`, `AX_PROG_CXX_FOR_BUILD`, `AX_CXX_COMPILE_STDCXX_11_NO_OVERRIDE`, `AX_DETECT_CLANG`, and an `LLVM_CONFIG` value supplied or found by the Clang detection macro.

## Integration Points

This file feeds the build of `extract_interface`, `plain_cpp`, `python`, and related generator sources. Generated config headers define compatibility macros consumed by `clang_wrap.h` and generator code to handle Clang/LLVM API differences.

## Risks

Cross-compilation is sensitive: the extractor runs on the build machine, so using host compiler settings would produce an unusable tool. Clang/LLVM API detection must match the headers actually used for compilation. Missing or stale `LLVM_CONFIG` dependencies can cause configure results to drift after LLVM upgrades.

## Test and Build Signals

Signals include `autoreconf`/`configure` completing, generated `isl_config.h` and `include/isl-interface/config.h` containing expected Clang feature macros, `make` building the interface extractor with the build compiler, and successful binding generation after LLVM or compiler changes.
