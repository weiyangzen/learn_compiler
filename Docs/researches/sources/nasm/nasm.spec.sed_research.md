# Research: sources/nasm/nasm.spec.sed

## Purpose
Sed fragment for RPM spec generation that replaces `@@PERLBUILDREQS@@` with the contents of `perlbreq.si`.

## Important APIs/Data Structures
No APIs. The single sed command matches the placeholder, reads `perlbreq.si`, and deletes the placeholder line.

## Control Flow
When sed processes a line containing `@@PERLBUILDREQS@@`, it executes `r perlbreq.si` to append file contents, then `d` to suppress the original placeholder.

## Dependencies
Depends on sed script semantics and the presence of `perlbreq.si` in the working directory used during spec generation.

## Integration Points
Packaging helper for injecting Perl build requirements into `nasm.spec`.

## Risks
The path is relative and unguarded. If the placeholder changes or `perlbreq.si` is absent, generated packaging metadata will be incomplete or fail.

## Test/Build Signals
Run sed against a template containing the placeholder and verify the placeholder is gone and `perlbreq.si` content appears exactly once.
