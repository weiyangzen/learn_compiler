# Research: sources/nasm/tools/mkdep.pl

## Purpose
Makefile dependency generator for NASM C sources. It scans C include directives, resolves headers across search paths, and inserts generated dependency rules into Makefiles or external dependency files.

## Important APIs/Data Structures
CLI supports -m, -M/--, -s, -i, -e, and -d. Important routines are scandeps, alldeps/_alldeps, convert_file, insert_deps, mycatdir, and mycatfile. Core data structures are %dep_path, %deps, %excludes, @files, @mkfiles, @searchdirs, and @must_exclude.

## Control Flow
The script parses arguments, scans source directories for .c/.h files, recursively scans quoted #include lines, then rewrites each Makefile below a generated barrier with dependency rules respecting embedded # @parameter hints.

## Dependencies
Depends on Perl modules File::Spec, File::Basename, File::Copy, File::Temp, and Fcntl; also depends on Makefile hint comments such as object-ending, path-separator, continuation, include-command, external, exclude, and selfrule.

## Integration Points
Feeds NASM build-system dependency sections and supports both inline and external dependency modes through EXTERNAL_DEPENDENCIES.

## Risks
Include parsing strips only simple comments and handles only quoted includes, so unusual C syntax can be missed. Filename collisions are warned but can still resolve ambiguously.

## Test/Build Signals
Validation signal is regenerated Makefile dependency blocks with correct paths, line wrapping, and include/externalization behavior; debug mode prints scan traces.
