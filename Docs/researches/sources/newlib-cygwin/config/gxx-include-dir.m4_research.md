# Research: sources/newlib-cygwin/config/gxx-include-dir.m4

## Purpose

`gxx-include-dir.m4` computes where C++ standard library headers will be installed. It centralizes the default include path logic for version-specific and cross-host GCC/libstdc++ configurations.

## Important APIs and Data Structures

- `TL_AC_GXX_INCLUDE_DIR` is the sole macro.
- Inputs include `with_gxx_include_dir`, `enable_version_specific_runtime_libs`, `gcc_version`, `with_cross_host`, and `target_alias`.
- Outputs are `gxx_include_dir` and `libstdcxx_incdir`.

## Control Flow

If `--with-gxx-include-dir=yes` is passed, configuration errors because a directory is required. If no explicit directory is provided, version-specific runtime libraries use `$(libsubdir)/include/c++`; otherwise the macro builds `c++/$(gcc_version)` under `${prefix}/include`, with an extra `${target_alias}` component for cross-host installations. An explicit directory bypasses defaults.

## Dependencies

The macro depends on configure options and GCC version variables supplied by the surrounding configure script. It uses only shell case logic and `AC_SUBST`.

## Integration Points

Generated Makefiles consume `gxx_include_dir` and `libstdcxx_incdir` when installing libstdc++ headers. GCC and libstdc++ configure scripts must keep their defaults consistent with this macro, as noted in the source comments.

## Risks

The path logic is sensitive to cross-host detection. A mismatched `with_cross_host` or `target_alias` can install headers into a host directory instead of a target directory. Changing the default here without matching GCC/libstdc++ consumers can split include installation and lookup paths.

## Test and Build Signals

Configure substitutions should show the expected include directory for default, version-specific, cross-host, and explicit `--with-gxx-include-dir` modes. Installation tests should place C++ headers where the compiler later searches for them.
