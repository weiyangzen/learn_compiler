# Research: sources/uclibc-ng/extra/scripts/unifdef.h

## Purpose
This header provides portability wrappers and standard includes for the bundled `unifdef` utility.

## Important APIs/Data Structures
It includes libc/system headers, defines local `warn`, `warnx`, `err`, `and errx replacements instead of using BSD err.h`, `maps fbinmode(fp) to fp`, `maps replace(old,new) to rename`, `and defines mktempmode`.

## Control Flow
Only `mktempmode` has runtime flow: it creates a temporary file with `mkstemp`, applies mode bits with `fchmod`, and returns a binary write `FILE *` through `fdopen`.

## Dependencies
It depends on `<sys/stat.h>`, `stdio/stdlib/string/unistd`, `mkstemp`, `fchmod`, `fdopen`, `rename`, `and errno`.

## Integration Points
`unifdef.c` includes this header and relies on the compatibility diagnostics and temporary-file helper for in-place header filtering.

## Risks
The diagnostic macros use GNU statement-expression syntax, so portability to non-GNU compilers is limited. `fchmod` failure is ignored in `mktempmode`.

## Test/Build Signals
Compiling `unifdef.c` validates the header's portability assumptions. In-place edits validate `mktempmode` and `replace`.
