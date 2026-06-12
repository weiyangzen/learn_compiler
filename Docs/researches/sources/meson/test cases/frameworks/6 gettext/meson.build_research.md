# Research: sources/meson/test cases/frameworks/6 gettext/meson.build

## Purpose
Defines a framework dependency integration test for `6 gettext`. project name `gettext example`.

## Important APIs/Data Structures
Meson call surface: `project`, `find_program`, `found`, `error`, `dependency`, `get_option`, `import`, `subdir`. Local variables/data objects: `gettext`, `xgettext`, `intl`, `itstool`, `i18n`. Build option reads: `static`.

## Control Flow
Evaluation starts at `project()` so Meson initializes language compilers and default options. It then descends into subdir(s) `po`, `src`, `data`, `data2`, `data3`, `generated` to extend the fixture. Dependency/tool discovery covers dependency calls `intl`, module imports `i18n`, and programs `gettext`, `xgettext`, `itstool`. The negative path is explicit through `error()` message(s): `MESON_SKIP_TEST gettext not found.`, `MESON_SKIP_TEST xgettext not found.`, `MESON_SKIP_TEST libintl/gettext functions not found.`. Conditionals and loops vary the graph by options, host platform, dependency availability, or compiler identity.

## Dependencies
external dependency lookup(s): `intl`; Meson module(s): `i18n`; helper program(s): `gettext`, `xgettext`, `itstool`; subdirectory fixtures: `po`, `src`, `data`, `data2`, `data3`, `generated`.

## Integration Points
Integrates with the Meson test suite as the build definition for `6 gettext` in the `frameworks` area. Companion source, option, and `test.json` files in the same directory provide compile inputs and harness expectations.

## Risks
The main risks are argument validation drift, platform-specific dependency availability, and changes in Meson interpreter semantics that could turn an expected failure into a skip or an unexpected pass.

## Test/Build Signals
Configure-time signal comes from Meson parsing this file and producing the expected case outcome. Build/test signal comes from declared target(s) none visible and registered test(s) none visible.
