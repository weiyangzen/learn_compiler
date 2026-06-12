# Research: sources/yasm/frontends/tasm/tasm-options.h

## Purpose
This header defines the TASM frontend option parsing contract used by `tasm-options.c` and `tasm.c`.

## Important APIs/Data Structures
The central type is `opt_option`, with fields `opt`, `takes_param`, `handler`, `extra`, `description`, and `param_desc`. It declares `not_an_option_handler`, `parse_cmdline`, and `help_msg`.

## Control Flow
The header itself has no executable control flow. It establishes that `parse_cmdline` iterates an option table and calls handler callbacks, while non-option operands are handled by frontend-provided code.

## Dependencies
It requires standard C types such as `size_t` to be available before inclusion, which is true through `util.h` in the implementation files. It also uses Splint-style annotations in comments.

## Integration Points
`tasm.c` builds its static option table using this structure and implements `not_an_option_handler`. `tasm-options.c` implements the parser and help printer against this header.

## Risks
The `handler` callback receives mutable `cmd` and `param` pointers into `argv`; handlers must not retain pointers beyond command-line storage unless ownership is clear. The API supports only one option spelling string and is intentionally narrower than `yasm-options.h`.

## Test/Build Signals
Compilation of `tasm.c` and `tasm-options.c` validates the contract. Runtime signal comes from `ytasm /h` showing every option from the table and option handlers receiving expected `extra` values.
