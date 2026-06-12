# Research: sources/yasm/frontends/yasm/yasm-options.c

## Purpose
This file implements the main Yasm command-line option parser for dash-style short and long options. It is shared by `yasm` and `vsyasm`.

## Important APIs/Data Structures
The public functions are `parse_cmdline(...)` and `help_msg(...)`, operating on `opt_option` from `yasm-options.h`. It calls frontend-provided `not_an_option_handler` for operands and `other_option_handler` for special unlisted options.

## Control Flow
`parse_cmdline` iterates `argv` after the program name. `--` ends option processing and sends the rest to `not_an_option_handler`. Long options require `--name=value` when they take parameters. Short options accept either attached parameters (`-ofile`) or the next argv element, except a next argument beginning with `-` is rejected as missing. Single-dash long options are also accepted. Unknown options are offered to `other_option_handler` before warning. `help_msg` formats combined short/long help strings into a fixed column layout.

## Dependencies
It depends on `util.h`, `ctype.h`, gettext, string helpers, and the parser contract in `yasm-options.h`.

## Integration Points
`yasm.c` and `vsyasm.c` each provide their own option tables and handlers. The parser directly shapes user-facing CLI behavior for module selection, preprocessing options, dependency generation, error style, and plugin loading.

## Risks
Short options that require a parameter cannot accept a following value beginning with `-`, which can affect negative numeric-looking arguments. The parser mutates `argv` strings by replacing `=` with `\0` for long options. `help_msg` uses fixed-size buffers with `sprintf`; future long option names or parameter descriptions could overflow.

## Test/Build Signals
Tests should cover `--`, `--long=value`, `-long=value`, attached short args, split short args, unknown options, accepted special `-O` options through `other_option_handler`, and help formatting for long combined option strings.
