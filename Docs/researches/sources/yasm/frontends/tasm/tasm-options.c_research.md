# Research: sources/yasm/frontends/tasm/tasm-options.c

## Purpose
This file implements the slash-style option parser used by the TASM-compatible `ytasm` frontend. It recognizes options beginning with `/` and formats TASM-style help output.

## Important APIs/Data Structures
The public functions are `parse_cmdline(...)` and `help_msg(...)`, declared in `tasm-options.h`. It operates on `opt_option` records containing option text, parameter requirements, a handler callback, an `extra` value, and help descriptions. Non-option arguments are delegated to the external `not_an_option_handler`.

## Control Flow
`parse_cmdline` walks `argv` after the program name. Slash-prefixed arguments are matched case-insensitively against the option table using `yasm__strncasecmp`; required parameters are taken either from the same argument suffix or the next argv element. Handler return value `0` means recognized success, and nonzero leaves the option unrecognized. Non-option arguments flow to `not_an_option_handler`. `help_msg` prints a header, each option formatted as `/opt` or `/opt <param>`, then a tail.

## Dependencies
It depends on `util.h` for memory/string/i18n helpers, `ctype.h`, gettext macros/functions, and the option contract in `tasm-options.h`.

## Integration Points
`tasm.c` supplies the option table, handlers, and non-option filename parsing. This parser is separate from the regular Yasm parser because TASM compatibility uses slash options and comma-separated file operands.

## Risks
Matching uses prefix comparison against each option's length, so table ordering matters for options like `/m`, `/ml`, `/mx`, and `/mv`. `help_msg` uses fixed 100-byte buffers and `sprintf`, so unusually long option descriptions or parameter names would be unsafe if added later. The `warnings` counter is unused except for local accounting.

## Test/Build Signals
Tests should exercise `/h`, `/version`, required arguments such as `/dNAME`, split arguments such as `/i path`, ambiguous `/m*` options, unknown options, and comma-separated filenames routed through `not_an_option_handler`.
