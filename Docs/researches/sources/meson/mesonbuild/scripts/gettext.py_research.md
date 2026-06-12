# Research: sources/meson/mesonbuild/scripts/gettext.py

## Purpose
Implements Meson's gettext helper subcommands for generating POT files and updating PO translations.

## Important APIs/Data Structures
Global `parser` defines `pot` and `update_po` command options. `read_linguas()` parses `LINGUAS`; `run_potgen()` invokes `xgettext`; `update_po()` runs `msgmerge` or `msginit`.

## Control Flow
`run()` parses args, computes the source subdirectory, obtains languages from `--langs` or `LINGUAS`, then dispatches. `pot` only generates the package POT. `update_po` generates POT first, then updates or initializes each language-specific PO file.

## Dependencies
Uses external gettext tools `xgettext`, `msgmerge`, and `msginit`. It reuses `meson_exe.run_exe` and `ExecutableSerialisation` to capture `msgmerge` output back into existing PO files.

## Integration Points
Called by Meson's i18n/gettext build targets. It consumes Meson-provided `@@`-separated argument lists and source-root/subdir options.

## Risks
`POTFILES.in` fallback to `POTFILES` is explicit, but missing both is a hard failure. `extra_args` and language lists depend on Meson's `@@` encoding. `msgmerge` capture rewrites files and needs correct output semantics.

## Test/Build Signals
Successful runs create or update `<pkg>.pot` and `<lang>.po`. Tests should include `LINGUAS` comments, explicit languages, missing POTFILES, `GETTEXTDATADIRS`, and both existing and new PO files.
