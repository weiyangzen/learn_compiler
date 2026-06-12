# Research: sources/newlib-cygwin/winsup/cygwin/scripts/update-copyright

## Purpose
This Perl script updates Red Hat copyright year lists based on CVS metadata and locally modified files. It runs CVS update/log commands, accumulates years per file, rewrites matching copyright lines, and preserves file mode.

## Important APIs/Data Structures
- `%files` maps filenames to year sets.
- `addwrap($indent, $copyright)` wraps long copyright lines while preserving comment indentation.
- `update_maybe($file, %dates)` scans and conditionally rewrites a file.

## Control Flow
The script marks files reported as modified by `cvs update` with the current year, then parses `cvs log -N -b` for historical commit years. At each file separator it calls `update_maybe` if the file exists. `update_maybe` finds a copyright stanza, ignores non-Red Hat stanzas, merges existing years with CVS years, generates a sorted year list, and if changed renames the original to `<file>.copyright`, writes the new file, and restores the original mode.

## Dependencies
It depends on Perl, `/usr/bin/cvs`, `File::stat`, local CVS metadata/server availability, and source files whose copyright comments match expected `Copyright ... Red Hat, Inc.` text.

## Integration Points
This is a repository maintenance helper rather than a runtime build component. It touches source files directly when invoked by maintainers.

## Risks
It is CVS-specific and may be obsolete in non-CVS workflows. It rewrites files in place after renaming the original, so interrupted runs can leave `.copyright` backups. The wrapping logic can behave poorly if no space occurs after the wrap threshold. It only updates the first matching stanza.

## Test/Build Signals
Tests should mock `cvs update` and `cvs log` output and verify year merging, wrapping, mode preservation, non-Red-Hat pass-through, and backup creation. Build impact is indirect through source metadata churn.
