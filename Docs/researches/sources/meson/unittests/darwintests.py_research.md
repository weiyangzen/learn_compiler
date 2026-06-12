# Research: sources/meson/unittests/darwintests.py

## Purpose

`darwintests.py` contains macOS-only integration tests for Meson behavior that depends on Darwin toolchain and binary formats. It validates bitcode flags, LTO/export-dynamic behavior, dylib version metadata, RPATH handling during build and install, Objective-C language standard selection, Darwin object architecture detection, and Rust rlib linkage to Apple frameworks.

## Important APIs/Data Structures

- `DarwinTests(BasePlatformTests)`: skipped unless `is_osx()` is true.
- `setUp()`: sets `platform_test_dir` to `test cases/osx`.
- `_get_darwin_versions(fname)`: runs `otool -L` on a built artifact and extracts compatibility/current versions.
- `_get_darwin_rpaths(fname)`: runs `otool -l` and extracts load-command RPATH paths.
- `_get_darwin_rpath_libraries(fname)`: runs `otool -L` and extracts `@rpath/...` library references.
- Individual tests exercise BasePlatformTests methods such as `init()`, `build()`, `run_tests()`, `install()`, `setconf()`, `wipe()`, `get_compdb()`, and `introspect()`.

## Control Flow

Every test starts from a Meson sample project under a Darwin, common, unit, Objective-C, Objective-C++, or Rust test directory. `test_apple_bitcode()` detects the host C compiler and only proceeds for Clang, configures with `-Db_bitcode=true`, verifies warnings and compile/link flags, then reconfigures with bitcode disabled and verifies the flags disappear. `test_apple_bitcode_modules()` and `test_apple_lto_export_dynamic()` configure known shared-module projects and verify they build and run with bitcode or LTO-related environment flags.

Library versioning configures and builds a macOS project, maps introspected target names to filenames, then uses `otool` output to compare expected compatibility/current version pairs. RPATH tests inspect load commands before and after install to verify Meson-created build RPATHs are removed from installed artifacts. The Rust framework test builds only an rlib, manually invokes `rustc --extern` against it, and executes the resulting program to confirm framework metadata is carried by the rlib.

## Dependencies

The file depends on `subprocess`, `re`, `os`, `platform`, and `unittest`. Meson imports include `MachineChoice`, `is_osx`, `version_compare`, and `detect_c_compiler`, plus `get_fake_env` from `run_tests`. It imports `BasePlatformTests` and all helper decorators from `helpers.py`, notably `skipIfNoPkgconfig` and `skip_if_not_language`.

## Integration Points

The tests integrate Meson with the Darwin linker, Clang, `otool`, install-name/RPATH handling, Objective-C and Objective-C++ compiler option generation, Rust compilation, and Apple framework linkage. They rely heavily on generated compile databases, `build.ninja`, Meson introspection target data, installed `DESTDIR` layout, and platform-specific sample projects.

## Risks

The suite is intentionally platform-specific and skipped outside macOS, so regressions can be missed on non-Darwin CI. It assumes availability and stable output from `otool`, Clang behavior for bitcode flags, and specific macOS version support for `-export_dynamic`. `test_darwin_get_object_archs()` expects `/bin/cat` to report both `x86_64` and `aarch64`, which is sensitive to host OS packaging and architecture. Manual `rustc` invocation in the Rust framework test bypasses Meson for the final executable and depends on Rust compiler availability.

## Test/Build Signals

Signals include Meson setup output warnings, compile database command contents, presence or absence of `-bitcode_bundle` in `build.ninja`, successful build and test runs, exact `otool -L` version tuples, exact RPATH lists before and after install, Objective-C compile standard flags, detected object architectures, and successful manual Rust compile/execute flow.
