# Research: sources/meson/test cases/frameworks/22 gir link order/meson-sample.c

## Purpose
Provides a C/C++ fixture source for `22 gir link order` in a framework dependency integration test, usually to give Meson a small compile, link, generator, JNI, plugin, or framework input.

## Important APIs/Data Structures
Declared/defined function(s): `meson_sample_new`, `meson_sample_class_init`. Include dependency surface: `meson-sample.h`, `get-prgname.h`, `fake-gthread.h`. Preprocessor symbols: none visible. Visible call sites: `G_DEFINE_TYPE`, `MESON_IS_SAMPLE`, `fake_gthread_fake_function`, `g_object_new`, `g_print`, `g_return_if_fail`, `get_prgname_get_name`, `meson_sample_class_init`, `meson_sample_init`, `meson_sample_new`, `meson_sample_print_message`.

## Control Flow
Control flow is intentionally small: Meson compiles the file into the target declared by the companion build file, then any `main`, exported library function, JNI entry point, or framework callback runs only when the associated executable or test is invoked.

## Dependencies
Depends on headers `meson-sample.h`, `get-prgname.h`, `fake-gthread.h` plus the compiler, linker, and framework/library dependencies supplied by the adjacent `meson.build`.

## Integration Points
Integrated by target source lists in the `22 gir link order` Meson fixture; its symbols are used to prove that include paths, generated files, module metadata, link order, or runtime loading behave as expected.

## Risks
Because the code is intentionally minimal, failures usually indicate build-system regressions rather than algorithmic bugs. The fragile areas are missing generated headers, platform-specific exported symbols, ABI mismatches, and dependencies that are optional on some hosts.

## Test/Build Signals
Compilation without diagnostics is the first signal. Stronger signals are successful target link, registered Meson tests returning zero, and runtime checks that the expected symbol or library can be loaded.
