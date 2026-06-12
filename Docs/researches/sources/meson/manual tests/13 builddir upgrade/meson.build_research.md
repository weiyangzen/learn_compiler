# Research: sources/meson/manual tests/13 builddir upgrade/meson.build

## Purpose
Meson build definition for a manual test fixture. It declares the project, dependencies/subprojects, build targets, installation behavior, and tests needed to exercise a specific Meson feature.

## Important APIs/Data Structures
Important Meson DSL calls include: project, both_libraries, executable, test, install_data, install_man, import, install_subdir, custom_target. Project declaration starts with `'check old builddirs in a stable release', 'c')`.

## Control Flow
Meson parses the file during setup, resolves declared dependencies or subprojects, creates targets from local sources, registers tests or install rules, and emits backend files. Custom targets or install scripts run later during build or install phases.

## Dependencies
Depends on Meson's DSL interpreter, sibling source files, declared external dependencies, and any wrap/subproject data referenced through `subproject()` or dependency fallbacks.

## Integration Points
Integrates the fixture sources with Meson's setup/build/test/install pipeline and with manual workflows that validate wraps, package generation, builddir upgrades, or timeout behavior.

## Risks
Risks include network-dependent subprojects, platform-specific dependencies, tests that require manual assets, and build definitions that intentionally trigger errors or timeouts for validation.

## Test/Build Signals
Signals are successful `meson setup`, backend build, registered `meson test` or `ninja test` results, and install/introspection results when the fixture is used by CI.
