# Research: sources/valgrind/auxprogs/compare-build-logs

## Purpose

`compare-build-logs` is a Perl utility that compares compiler invocations found in two build logs. It checks whether each output file is built in both logs with the same set of options, ignoring option order and selected build-system wrappers.

## Important APIs and Data Structures

- Command-line options choose compiler interception (`--gcc` default or `--clang`) and verbose mode (`-v`).
- `%cmd1` and `%cmd2` map relative output file names to compiler command lines.
- `read_log_file()` tracks `make` directory entries, identifies compiler invocation lines, joins continuation lines, extracts output file names from `-o`, and returns the command map.
- `compare_invocations()` removes embedded backtick `test -f ...` snippets and `-o` output arguments, splits remaining command lines into token sets, and reports missing tokens.
- `extract_file()` returns the argument to `-o` or `UNKNOWN`.

## Control Flow

After option parsing and argument validation, the script reads both logs, compares all files found in the first against the second, then reports files present only in the second. It exits zero after reporting differences; differences are printed rather than encoded as a nonzero status.

## Dependencies

It depends on Perl, `Getopt::Long`, build logs containing GNU make "Entering directory" lines, and compiler invocations whose executable token contains the selected compiler string and whose output file is specified with `-o`.

## Integration Points

The script helps compare Valgrind builds across configurations, compilers, generated makefiles, or platforms. It can be used with logs from compiler bootstrap or Valgrind builds to identify divergent flags.

## Risks

The comparison is only a necessary condition: token sets ignore ordering, duplicate options, quoting, and options with order-sensitive semantics. It strips only one `-o` occurrence and one backtick expression. Regexes assume a specific log style and can miss compiler wrappers or paths that do not match `^\s*[^\s]*$compiler\s`.

## Test and Build Signals

Signals include verbose counts of compiler invocations, no missing-file messages, and no missing-token messages for equivalent logs. Synthetic logs with reordered flags should compare cleanly, while added/removed flags should be reported.
