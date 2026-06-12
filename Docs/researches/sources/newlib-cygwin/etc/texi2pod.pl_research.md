# Research: sources/newlib-cygwin/etc/texi2pod.pl

## Purpose
This Perl script performs a deliberately limited conversion from Texinfo input to Perl POD output. It is meant for extracting manpage-ready sections from Texinfo manuals, especially sections marked with `@c man begin` and `@c man end` comments.

## Important APIs/Data Structures
The command-line interface accepts `-D name[=value]` feature definitions, `-I dir` include search paths, `--no-split` for makeinfo compatibility, and optional input/output filenames. Important globals include `%defs` for Texinfo variables and feature toggles, `%sects` for accumulated POD sections, `$output` and `$skipping` for current emission state, `$section` for active section text, and stacks `@endwstack`, `@skstack`, `@icstack`, and `@instack` for nested block, skip, item, and include state. Subroutines are `usage`, `postprocess`, `unmunge`, `add_footnote`, and `gensym`.

## Control Flow
Argument parsing builds definitions and include paths, then the script opens stdin or the named input. It reads line by line, discarding Texinfo commands that are irrelevant to manpages, recognizing title metadata, and enabling output only inside selected manpage blocks. It handles conditionals even while skipping so nested `@ifset`, `@ifclear`, `@ignore`, `@menu`, `@iftex`, and `@copying` remain balanced. Non-skipped text is transformed through entity replacement, block handlers, list/table/example handlers, include expansion, and final `postprocess`. After all files are read, it prints POD sections in a fixed manpage order.

## Dependencies
It depends on Perl with warnings enabled, basic file I/O, and Texinfo documents that use the expected GCC-style manpage comment markers. It avoids importing `Symbol.pm` by implementing a local `gensym`.

## Integration Points
The output POD is suitable for downstream tools such as `pod2man`. The `-D` flags select manpage variants and also substitute `@value{...}` expressions. `@include` support integrates split Texinfo sources through the current directory, the input file base directory, and explicit `-I` paths.

## Risks
The converter is intentionally incomplete; unsupported Texinfo constructs may be dropped, mis-rendered, or trigger `unknown command` errors. The footnote logic increments the counter both in `postprocess` and `add_footnote`, which is a behavior to preserve carefully if compatibility matters. The parser is regex-based and not a full Texinfo parser, so nested braces and complex markup are fragile.

## Test/Build Signals
Useful checks are invoking the script on a known Texinfo manpage source with representative `-D` flags and validating the resulting POD through `podchecker` or `pod2man`. Include failures produce `cannot find` errors, unbalanced blocks produce `@end ... without` or mismatch errors, and missing title metadata ends with `No filename or title`.
