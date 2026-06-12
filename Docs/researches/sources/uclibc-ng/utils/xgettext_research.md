# Research: sources/uclibc-ng/utils/xgettext

## Purpose
`xgettext` is a shell compatibility stub, not a full GNU gettext extractor. It accepts many common `xgettext` options, records output naming options, and creates an empty `.po` file so build systems that expect `xgettext` can proceed without real message extraction.

## Important APIs/Data Structures
- `spliteq ARG` returns the substring after the first `=`, used for `--option=value` forms and also tolerating plain values.
- `syntax` prints a short usage line and exits with failure.
- `show_version` prints a fake version string and exits successfully.
- Shell variables: `outputfile`, `outputdir`, `domain defaulting to messages`, `and force for --force-po` though it is not used later.

## Control Flow
The script loops over leading options with a `case statement. Recognized options either set domain`, `outputfile`, `or outputdir; shift past an option argument; or no-op for compatibility. The loop stops on the first non-option argument. If the output file is -`, `the script exits without writing. Otherwise it defaults the output directory to . and the output file to ${domain}.po`, then touches the requested path.

## Dependencies
It requires `/bin/sh`, `printf`, `and touch. It does not invoke gettext`, `parse input files`, `or read --files-from` content.

## Integration Points
This script integrates with uClibc-ng build rules that may invoke `xgettext` during internationalization-related steps. Its role is to satisfy command presence and output-file expectations in minimal environments.

## Risks
- The final `touch $outputdir/$outputfile` is unquoted, so spaces, glob characters, or empty/malicious option values can change behavior.
- `--files-from` and input files are ignored, so translations are silently empty.
- `show_version` includes a comma in the `printf` invocation, producing unusual output compared with GNU `xgettext`.
- Options that require arguments can consume an empty `$1` without validation.

## Test/Build Signals
The main build signal is that make rules expecting a `.po file see it created. Direct smoke checks should cover default output (messages.po)`, `-d domain`, `--default-domain=domain`, `-o file`, `--output=file`, `--output-dir=dir`, `-p dir`, `and --output=-`.
