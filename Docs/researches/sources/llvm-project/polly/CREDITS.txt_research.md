# Research: sources/llvm-project/polly/CREDITS.txt

## Purpose
Documents a partial, greppable contributor credits list for Polly.

## Important APIs/data structures
This is a structured text metadata file rather than code. Records use field prefixes such as `N` for name, `E` for email, `W` for web address, `P` for PGP key/fingerprint, `D` for description, and `S` for snail-mail address.

## Control flow
There is no executable control flow. The file starts with maintenance instructions, then lists contributors sorted by surname with one or more metadata lines per person.

## Dependencies
No build dependencies are declared in this file. Any tooling that formats or searches credits depends on the documented field format.

## Integration points
Used by humans and possible scripts to identify historical Polly contributors and contribution areas.

## Risks
Because it is manually maintained, entries can become stale or incomplete. The sorted-by-surname convention matters for future edits.

## Test/build signals
No direct build signal. The practical validation is that the file remains parseable by simple grep/beautification scripts and follows the documented field format.
