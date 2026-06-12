# Research: sources/make/src/gettext.h

## Purpose
`gettext.h` centralizes conditional internationalization support. It includes GNU `libintl.h` when native language support is enabled and otherwise defines no-op translation macros so the rest of GNU Make can call gettext APIs unconditionally.

## Important APIs and Data Structures
When `ENABLE_NLS` is true, the public API comes from `<libintl.h>`. When it is false, the header defines identity macros for `gettext`, `dgettext`, `dcgettext`, plural forms such as `ngettext`, and text-domain helpers such as `textdomain`, `bindtextdomain`, and `bind_textdomain_codeset`.

`gettext_noop(String)` marks strings for extraction without translating them at that call site.

## Control Flow
There is no runtime control flow. Compile-time branching chooses between real NLS declarations and identity macro fallbacks. The plural fallback selects the singular message when `N == 1`, otherwise the plural message.

## Dependencies
The only external dependency is `<libintl.h>` under `ENABLE_NLS`. The disabled-NLS branch relies on `const` being available or supplied by configuration for old pre-ANSI systems.

## Integration Points
Files across GNU Make can use `_()`-style wrappers or direct gettext APIs without guarding every call. Message extraction tools can use `gettext_noop()` markers for static strings whose translation occurs later.

## Risks
The disabled-NLS macros evaluate their arguments according to macro rules, so callers should avoid expressions with surprising side effects. `gettext_noop()` only works for literal strings and simple extraction scenarios; concatenated or computed strings are explicitly not suitable. Build configuration must define `ENABLE_NLS` consistently with linked libraries.

## Test and Build Signals
Build signals are successful compilation with `ENABLE_NLS=1` and `ENABLE_NLS=0`. Runtime smoke tests should confirm translated diagnostics when catalogs are enabled and unchanged English strings when NLS is disabled.
