# Research: sources/nasm/tools/cleanfile

## Purpose
Perl maintenance utility that cleans text files by removing trailing whitespace, normalizing space-tab mixtures, dropping final blank lines, and reporting over-wide lines.

## Important APIs/Data Structures
CLI accepts -width/-w and file paths. Key routines are clean_space_tabs and strwidth. Data structures include @files, @lines, @blanks, and byte counters for input/output.

## Control Flow
Parses options, opens each file read/write, rejects binary files containing NUL, processes lines, buffers removable blank lines, writes back only if byte counts changed, and truncates the file.

## Dependencies
Depends on Perl, File::Basename, byte-mode file IO, and writable target files.

## Integration Points
Used as a repository hygiene tool before committing patches or releases.

## Risks
It is destructive by design and rewrites files in place. Unicode width is approximated by character count outside bytes mode; line-ending changes can be significant.

## Test/Build Signals
Signals include stderr file/status messages, over-width warnings, and changed file contents when cleanup is applied.
