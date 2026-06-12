# Research: sources/meson/mesonbuild/scripts/vcstagger.py

## Purpose
Generates a configured output file by replacing a placeholder with a version-control-derived string or fallback value.

## Important APIs/Data Structures
`config_vcs_tag(infile, outfile, fallback, source_dir, replace_string, regex_selector, cmd)` performs command execution and replacement. `run(args)` maps positional arguments to that function.

## Control Flow
The helper runs `cmd` in `source_dir`, applies `regex_selector` to stdout, and uses capture group 1 as the replacement. Any exception falls back to the supplied fallback. It writes the output only if content differs.

## Dependencies
Uses standard `subprocess`, `re`, `os`, and file I/O.

## Integration Points
Used by Meson's `vcs_tag()` functionality to produce version headers or source files without updating mtimes unnecessarily.

## Risks
The regex must contain a first capture group. Broad exception handling hides command, decode, and regex failures by design. Replacement is global over the input file.

## Test/Build Signals
Tests should verify fallback use, regex extraction, unchanged output mtime preservation, and replacement across a template file. Build signals include generated version files updating only when the VCS string changes.
