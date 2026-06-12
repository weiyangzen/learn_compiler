# Research: sources/newlib-cygwin/missing

## Purpose
`missing` is an Automake helper wrapper for optional maintainer tools. It runs a requested program and, when that program is missing or too old, emits targeted advice explaining which package is needed and when the tool is usually required.

## Important APIs/Data Structures
The command-line interface accepts `--help`, `--version`, `--is-lightweight`, optional legacy `--run`, and then `PROGRAM [ARGUMENT]...`. It recognizes maintainer programs such as `aclocal`, `autoconf`, `autoheader`, `autom4te`, `automake`, `makeinfo`, `bison`, `yacc`, `flex`, `lex`, and `help2man`.

The main shell functions are `program_details`, which prints package URLs for Autoconf/Automake-related tools, and `give_advice`, which normalizes a tool name and prints contextual guidance. Exit status `127` means missing, while `63` means probably too old.

## Control Flow
The script first validates options. `--is-lightweight` exits successfully for macro probes; `--run` is stripped for older Automake callers. It then executes the requested command directly and records the status. If the command succeeds, the wrapper exits successfully. If the command fails during `--version` or `--help`, the original status is returned without advice. For status `63` or `127`, it selects an explanatory message and pipes `give_advice` through `sed` to prefix warning lines before returning the original status. Other failures are passed through unchanged.

## Dependencies
The script depends on a POSIX shell, `sed`, `printf`, and the requested external tool. Advice text references GNU software, Perl, Flex, Texinfo, Bison, Help2man, and GNU make as possible dependencies, but the script itself does not install or locate them.

## Integration Points
Generated Makefiles call this script when maintainer-generated files appear out of date but the corresponding maintainer tool might not be installed. It is part of the Automake support set used by source distributions, allowing ordinary builds to fail with actionable messages rather than cryptic command-not-found output.

## Risks
The wrapper only gives advice for exit statuses `63` and `127`; tools that fail with other statuses propagate without explanation. Program normalization strips `gnu-`, `gnu`, and `g` prefixes, which is useful for GNU-prefixed commands but could classify an unusual command name unexpectedly. The advice can be misleading if a generated file is stale for reasons unrelated to maintainer edits.

## Test/Build Signals
Signals include `./missing --help`, `./missing --version`, and `./missing --is-lightweight` returning expected output/status. Build-time signals are warning blocks for missing tools and unchanged propagation of real tool failures. A normal build from a complete distribution should not need to invoke maintainer tools through this script except for freshness checks.
