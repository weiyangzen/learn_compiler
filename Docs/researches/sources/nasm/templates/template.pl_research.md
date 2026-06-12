# Research: sources/nasm/templates/template.pl

## Purpose
`template.pl` is a Perl script template with a shebang and NASM project license header.

## Important APIs/Data Structures
The only executable-facing API is the shebang `#!/usr/bin/perl -`. No Perl variables, subroutines, modules, or output are defined.

## Control Flow
Running the template performs no script actions after Perl parses the comments.

## Dependencies
It depends on `/usr/bin/perl` being the intended interpreter path for copied scripts and on project SPDX header conventions.

## Integration Points
New Perl helper scripts can begin from this file to preserve interpreter and license boilerplate.

## Risks
The template lacks `use strict`, `use warnings`, and any argument handling; copied scripts should add the appropriate runtime discipline. The shebang path may need adjustment for environments that require `env perl`.

## Test/Build Signals
The template should parse as an empty Perl script. Real copied scripts need their own functional tests and should continue to satisfy header checks.
