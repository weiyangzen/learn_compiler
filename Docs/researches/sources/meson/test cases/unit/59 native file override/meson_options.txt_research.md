# Research: sources/meson/test cases/unit/59 native file override/meson_options.txt

## Purpose
- Defines user-configurable Meson options for a Meson unit-test fixture.
- These options are consumed by adjacent `meson.build` files or by command-line/native/cross-file override tests.

## Important APIs/Data Structures
- Option names: `def_bindir`, `def_datadir`, `def_includedir`, `def_infodir`, `def_libdir`, `def_libexecdir`, `def_localedir`, `def_localstatedir`, `def_mandir`, `def_prefix`, `def_sbindir`, `def_sharedstatedir`, `def_sysconfdir`.
- Option types observed: `string`.
- Default/value expressions: `'binfoo'`, `'datafoo'`, `'includefoo'`, `'infofoo'`, `'libfoo'`, `'libexecfoo'`, `'localefoo'`, `'localstatefoo'`.

## Control Flow
- Meson reads this file at setup/reconfigure time before resolving `get_option()` calls in the matching build definitions.
- Command-line, native-file, cross-file, and subproject option overrides may replace these defaults depending on the fixture.
- There is no imperative runtime flow; behavior is declarative option registration.

## Dependencies
- Depends on Meson option parser semantics.
- Integrated with local `meson.build` files that call `get_option()` for these names.
- No compiled-language includes or imports are present.

## Integration Points
- Option metadata is attached to project scope for `sources/meson/test cases/unit/59 native file override`.
- It feeds introspection/buildoptions output and configure-time option validation.
- Subproject options remain scoped unless Meson command-line syntax promotes or overrides them.

## Risks
- Renaming options breaks command-line fixture expectations and adjacent `get_option()` calls.
- Changing choices/defaults can invalidate introspection snapshots or reconfigure behavior.
- Whitespace is low risk, but Meson syntax and quoting must stay valid.

## Test/Build Signals
- Setup signal: `meson setup` accepts the option declarations.
- Reconfigure/introspection signal: option values appear with expected type, value, and scope.
- Source size signal: 13 lines.
