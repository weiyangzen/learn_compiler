# Research: sources/pkgconf/meson_options.txt

## Purpose
Declares pkgconf's project-specific Meson options for overriding system include/library directories and enabling libFuzzer builds.

## Important APIs/Data Structures
The options are `with-system-libdir` and `with-system-includedir` as strings defaulting to empty, plus `fuzzing` as a boolean defaulting to false.

## Control Flow
Meson reads these declarations before evaluating `meson.build`; empty directory options cause the build file to derive defaults from prefix/libdir/includedir, while `fuzzing=true` requests extra fuzzer targets subject to compiler and host checks.

## Dependencies
Consumed directly by `sources/pkgconf/meson.build` through `get_option()`. No runtime libraries are referenced here.

## Integration Points
These options expose build-time policy to packagers and cross-build users without editing source files.

## Risks
Incorrect system directory overrides can change filtering behavior for compiler and linker flags; enabling fuzzing on unsupported platforms emits a warning and disables the requested mode.

## Test/Build Signals
`meson configure` should list all three options; `meson setup -Dwith-system-libdir=... -Dwith-system-includedir=... -Dfuzzing=true` validates option parsing and downstream handling.
