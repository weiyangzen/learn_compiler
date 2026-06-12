# Research: sources/meson/mesonbuild/compilers/mixins/emscripten.py

## Purpose

This file provides shared Emscripten C/C++ behavior. It adapts compiler test output naming, wraps JavaScript libraries as Emscripten `--js-library` arguments, exposes a thread-count option, and implements `.js` library lookup.

## Important APIs/Data Structures

`wrap_js_includes()` converts bare `.js` arguments to `--js-library <file>`. `EmscriptenMixin` implements `_get_compile_output()`, `thread_link_flags()`, `get_options()`, `native_args_to_unix()`, `get_dependency_link_args()`, and `find_library()`.

## Control Flow

Compile checks use `output.js` for link mode and `output.o` otherwise because `emcc` infers output type from the suffix. Thread link flags always start with `-pthread` and optionally add `-sPTHREAD_POOL_SIZE=<count>` from the language-specific thread-count option. `.js` library lookup accepts absolute paths or searches supplied `extra_dirs`; non-`.js` libraries delegate to the superclass.

## Dependencies

The module depends on `os.path`, Meson `options`, `mesonlib`, `OptionKey`, `LibType`, and `CompileCheckMode`. Type-only imports reference `Compiler` and `Dependency`.

## Integration Points

Concrete Emscripten C/C++ compilers compose this mixin after `detect.py` recognizes `Emscripten`. Dependency link args and native argument conversion route through `wrap_js_includes()`, allowing Meson dependencies to reference JS glue libraries.

## Risks

Emscripten output naming differs from normal native compilers, so using generic suffixes can invalidate tests. JS library lookup requires either an absolute path or explicit directories and raises when neither is supplied. Thread-count defaults are arbitrary and must match project expectations.

## Test/Build Signals

Signals include compiler checks producing `.js` for link mode, JavaScript dependency args being rewritten to `--js-library`, thread flags reflecting configured counts, and `.js` library lookup succeeding only for existing files.
