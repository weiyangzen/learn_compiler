# Research: sources/meson/test cases/java/9 jni/lib/com_mesonbuild_JniTest.c

## Purpose
Provides a C/C++ fixture source for `9 jni` in a Java language support test, usually to give Meson a small compile, link, generator, JNI, plugin, or framework input.

## Important APIs/Data Structures
Declared/defined function(s): `Java_com_mesonbuild_JniTest_jni_1test`. Include dependency surface: `jni.h`, `com_mesonbuild_JniTest.h`. Preprocessor symbols: none visible. Visible call sites: `Java_com_mesonbuild_JniTest_jni_1test`, `return`.

## Control Flow
Control flow is intentionally small: Meson compiles the file into the target declared by the companion build file, then any `main`, exported library function, JNI entry point, or framework callback runs only when the associated executable or test is invoked.

## Dependencies
Depends on headers `jni.h`, `com_mesonbuild_JniTest.h` plus the compiler, linker, and framework/library dependencies supplied by the adjacent `meson.build`.

## Integration Points
Integrated by target source lists in the `9 jni` Meson fixture; its symbols are used to prove that include paths, generated files, module metadata, link order, or runtime loading behave as expected.

## Risks
Because the code is intentionally minimal, failures usually indicate build-system regressions rather than algorithmic bugs. The fragile areas are missing generated headers, platform-specific exported symbols, ABI mismatches, and dependencies that are optional on some hosts.

## Test/Build Signals
Compilation without diagnostics is the first signal. Stronger signals are successful target link, registered Meson tests returning zero, and runtime checks that the expected symbol or library can be loaded.
