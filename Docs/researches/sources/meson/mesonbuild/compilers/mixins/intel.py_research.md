# Research: sources/meson/mesonbuild/compilers/mixins/intel.py

## Purpose

This file provides mixins for Intel compiler families: classic ICC-style GNU-like compilers, Intel LLVM-like compilers, and Intel Windows/MSVC-like compilers. It defines Intel-specific debug/optimization flags, OpenMP flags, PCH behavior, diagnostic promotion for argument checks, profiling flags, and Windows PCH naming.

## Important APIs/Data Structures

`IntelGnuLikeCompiler` extends `GnuLikeCompiler` and sets `id = 'intel'`, `DEBUG_ARGS`, and `OPTIM_ARGS`. `IntelLLVMLikeCompiler` currently provides LLVM Intel OpenMP flags. `IntelVisualStudioLikeCompiler` extends `VisualStudioLikeCompiler`, sets `id = 'intel-cl'`, and defines MSVC-style debug/optimization/check behavior.

## Control Flow

Classic Intel initialization calls the GNU-like base then narrows `base_options` because older ICC lacks sanitizer, color, and LTO support. Compiler argument checks append diagnostic-error switches so ignored or unsupported options fail. OpenMP flags are selected by Intel compiler version for GNU-like ICC and by `/Qopenmp` for Windows. PCH use builds Intel-specific argument sequences.

## Dependencies

The module depends on `os`, typing, `mesonlib`, `CompileCheckMode`, `GnuLikeCompiler`, `VisualStudioLikeCompiler`, and `OptionKey`.

## Integration Points

Concrete Intel C/C++/Fortran classes inherit these mixins after detection in `detect.py`. The mixins integrate with Meson's build options, PCH generation, profiling options, OpenMP dependency detection, and compiler argument feature checks.

## Risks

Intel's ignored-option diagnostics must remain accurate or feature checks can produce false positives. Classic ICC intentionally disables several GNU-like options despite inheriting from `GnuLikeCompiler`. Windows and POSIX Intel compilers have different flag syntaxes and must not be mixed.

## Test/Build Signals

Signals include correct `/Q...` vs `-...` flag generation, failed `has_argument()` checks for ignored options, PCH files using `.pchi` for GNU-like Intel, OpenMP flag changes around version 15, and profile generate/use flags matching compiler family.
