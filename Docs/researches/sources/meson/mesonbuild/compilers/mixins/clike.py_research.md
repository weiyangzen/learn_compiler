# Research: sources/meson/mesonbuild/compilers/mixins/clike.py

## Purpose

This file provides the large shared layer for C-like compilers. It implements compiler argument containers, default compile/link flags, header/function/type/size/alignment probes, cross-compile integer search, preprocessor define extraction, symbol-prefix detection, library/framework discovery, thread flags, argument checks, function attribute checks, assertions, and preprocessor compiler clones.

## Important APIs/Data Structures

`CLikeCompilerArgs` extends `arglist.CompilerArgs` with deduplication rules and native conversion that can group static libraries for GNU-like linkers and remove default `-isystem` paths. `CLikeCompiler` defines caches `find_library_cache` and `find_framework_cache`, `internal_libs`, and many public methods such as `check_header()`, `has_header()`, `has_function()`, `compute_int()`, `sizeof()`, `alignment()`, `get_define()`, `find_library()`, `find_framework()`, `has_multi_arguments()`, `has_multi_link_arguments()`, and `get_preprocessor()`.

## Control Flow

Build checks flow through `build_wrapper_args()`, which combines dependency compile/link args, environment args, compiler check args, and linker-wrapped flags. Native probes compile and run generated programs; cross probes compile boolean expressions and binary-search values. Library lookup first tries `-lfoo`, then searches explicit and compiler library directories using platform naming patterns, optionally validating by linking. Framework lookup runs compiler probes with `-framework`.

## Dependencies

The module depends on `arglist`, `mesonlib`, `mlog`, linker mixins/classes, `LibType`, core compiler definitions, `CompileCheckMode`, and `VisualStudioLikeCompiler`. It also uses standard modules including `collections`, `functools`, `glob`, `itertools`, `os`, `re`, `subprocess`, `copy`, and `Path`.

## Integration Points

Most C, C++, Objective-C, Objective-C++, and Fortran-like compilers inherit this layer directly or indirectly. Meson dependency detection, configuration checks, target link argument generation, framework search, and preprocessor mode all depend on these methods. It also adapts behavior based on `self.info`, `self.environment`, `self.linker`, and dependency objects.

## Risks

This layer has broad blast radius. Argument ordering and deduplication affect reproducibility and link success. Cross checks can be slow or wrong if compiler diagnostics are unusual. Library search must respect platform naming, architecture, system-directory filtering, and OpenBSD versioned shared library ordering. Function checks must avoid false positives from libc stubs, compiler builtins, and optimized-away symbols.

## Test/Build Signals

Signals include correct native argument conversion, successful header/function/type checks, accurate `compute_int()`/`sizeof()`/`alignment()` results in native and cross modes, stable library/framework cache behavior, correct handling of system include directories, and proper preprocessor clone behavior for arbitrary file suffixes.
