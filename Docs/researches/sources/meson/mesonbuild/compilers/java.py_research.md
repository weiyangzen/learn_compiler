# Research: sources/meson/mesonbuild/compilers/java.py

## Purpose

This file implements Meson's Java compiler adapter. It models `javac` as both compiler and linker through `BasicLinkerIsCompilerMixin`, defines Java warning/debug/output behavior, provides Java-specific path normalization, and customizes sanity checking so Meson can compile and run a small class.

## Important APIs/Data Structures

`java_debug_args` maps debug state to `javac` debug flags. `JavaCompiler` sets `language = 'java'`, `id = 'unknown'`, and `_WARNING_LEVELS` for warning levels `0` through `3`. Important methods include `get_warn_args()`, `get_werror_args()`, `get_output_args()`, `compute_parameters_with_absolute_paths()`, `_sanity_check_filenames()`, `_sanity_check_run_with_exe_wrapper()`, `_sanity_check_source_code()`, `sanity_check()`, `needs_static_linker()`, `get_optimization_args()`, and `get_debug_args()`.

## Control Flow

The compiler writes classes and generated sources with `-d` and `-s`, defaulting an empty output name to `./`. During sanity checking it creates a `SanityCheck` directory, compiles a minimal class, locates a JVM with `shutil.which('java')`, and runs the class through `java -cp <basedir> <basedir>`. Path parameters following `-cp`, `-classpath`, or `-sourcepath` are converted to build-dir-relative normalized paths.

## Dependencies

The file depends on `os`, `shutil`, `textwrap`, `EnvironmentException`, the base `Compiler`, and `BasicLinkerIsCompilerMixin`. Type-only imports reference `Environment` and `MachineChoice`.

## Integration Points

`detect_java_compiler()` in `detect.py` creates `JavaCompiler` after probing `javac -version`. The backend relies on `get_output_args()` for generated class/source placement and on linker-is-compiler defaults to avoid requiring a separate static linker. Sanity execution depends on a JRE being available even though detection probes the compiler.

## Risks

The sanity runner assumes the Java launcher is named `java` and available on `PATH`. Older Java versions require the output directory to exist before compilation. Java optimization and PIC/PCH methods intentionally return empty values; generic callers must tolerate unsupported native-code concepts.

## Test/Build Signals

Useful signals are successful `javac -version` detection, successful compilation of the `SanityCheck` class, successful JVM execution through the sanity wrapper, and correct classpath/sourcepath normalization when build directories are relocated.
