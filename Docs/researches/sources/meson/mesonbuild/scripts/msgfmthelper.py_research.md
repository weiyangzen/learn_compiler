# Research: sources/meson/mesonbuild/scripts/msgfmthelper.py

## Purpose
Wraps `msgfmt` for building translated desktop/appdata/XML-style files from a template and PO directory.

## Important APIs/Data Structures
The global parser takes input template, output path, msgfmt output type, PO directory, optional msgfmt executable, optional gettext data dirs, and extra msgfmt arguments. `run(args)` is the entry point.

## Control Flow
`run()` parses arguments, optionally creates an environment with `GETTEXTDATADIRS`, and executes `[msgfmt, --<type>, -d, podir, --template, input, -o, output]` plus extras.

## Dependencies
Uses external `msgfmt` and standard `subprocess`/`os`.

## Integration Points
Used by Meson's i18n module for generated translation merge targets. It adapts Meson options to gettext command-line shape.

## Risks
The `type` positional is converted directly into a `--type` flag, so callers must validate or provide known msgfmt modes. Extra args are passed through without interpretation.

## Test/Build Signals
Successful runs produce the requested output and return `msgfmt`'s exit code. Tests should cover datadirs env propagation, extra args, and invalid type/tool failures.
