# Research: sources/newlib-cygwin/winsup/cygwin/scripts/cygwin-shilka

## Purpose
This shell wrapper runs `shilka` on a `.shilka` input and post-processes the generated C output into the target file. It strips generated helper definitions and line directives that Cygwin does not want in the checked-in/generated C artifact.

## Important APIs/Data Structures
- Input `$1` is the `.shilka` source.
- Output `$2` is the cleaned C file.
- Intermediate generated file is `$(basename $1 .shilka).c`.

## Control Flow
The script computes the intermediate C filename, runs `shilka -length -strip -no-definitions`, pipes the generated file through `sed` filters, writes the requested output, and removes the intermediate C file only if all prior commands succeed. Filters remove the first four lines, `KR_reset`, `KR_output_statistics`, and `#line` directives.

## Dependencies
It depends on `/bin/sh`, `basename`, `shilka`, `sed`, and `rm`. The command chain relies on `&&` to stop after any failure.

## Integration Points
This is a generator helper used by build rules that convert keyword recognizer definitions into C code. It overlaps conceptually with `gendevices`, which also invokes Shilka and removes similar helper output.

## Risks
The filters are tightly coupled to Shilka's generated C shape. A generator version change could leave unwanted functions in output or remove real code. The intermediate file is created in the current working directory, so concurrent runs with the same basename can collide.

## Test/Build Signals
Signals include successful generation from a known `.shilka` fixture, absence of `KR_reset`, `KR_output_statistics`, and `#line` in output, and nonzero exit if Shilka fails.
