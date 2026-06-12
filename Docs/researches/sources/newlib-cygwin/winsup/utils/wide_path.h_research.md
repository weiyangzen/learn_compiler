# Research: sources/newlib-cygwin/winsup/utils/wide_path.h

## Purpose

`wide_path.h` defines a small RAII helper class, `wide_path`, that converts a multibyte Win32 path to a wide-character Win32 path and optionally prepends the long-path prefix when needed.

## Important APIs and Data Structures

- `wide_path` owns a `wchar_t *wp` allocated with `malloc`.
- The converting constructor uses `mbstowcs()` to measure and convert the input path.
- If `do_prefix` is true, length is at least `MAX_PATH`, and the path does not already start with `\\?\`, the constructor prepends `\\?\`.
- UNC paths beginning with `\\` are converted to the `\\?\UNC\...` form by adding `UNC` and advancing past one leading slash.
- `operator const wchar_t *()` exposes the converted buffer.

## Control Flow

Construction computes the target length, allocates space for the optional prefix, conditionally writes prefix components, converts the remaining multibyte path, and stores the pointer. Destruction frees the allocation if present.

## Dependencies

The header depends on C wide-character conversion and allocation functions. It also uses `MAX_PATH` and `strncmp`, so consumers must include headers that provide those symbols before or alongside this header.

## Integration Points

The class is intended for Cygwin utilities that call wide Win32 APIs with paths that may exceed traditional `MAX_PATH` limits.

## Risks

`mbstowcs(NULL, ...)` returns `(size_t)-1` on invalid multibyte input, but the constructor stores it in `int` without explicit error handling. Copying is not disabled, so accidental copies would double-free. Header dependencies are implicit rather than self-contained.

## Test and Build Signals

Build signals include successful inclusion in translation units with Win32 path constants available. Runtime signals include correct conversion of short paths, long local paths, long UNC paths, already-prefixed paths, and graceful behavior expectations for invalid multibyte input.
