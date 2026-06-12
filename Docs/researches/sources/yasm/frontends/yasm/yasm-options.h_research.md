# Research: sources/yasm/frontends/yasm/yasm-options.h

## Purpose
This header defines the shared dash-option parser contract used by the main `yasm` frontend and the `vsyasm` frontend.

## Important APIs/Data Structures
The central type is `opt_option`, with short option `sopt`, long option `lopt`, `takes_param`, callback `handler`, `extra`, `description`, and `param_desc`. It declares `not_an_option_handler`, `other_option_handler`, `parse_cmdline`, and `help_msg`.

## Control Flow
The header has no executable flow; it defines callback signatures that allow frontend-specific parsing outcomes while sharing the generic scanner in `yasm-options.c`.

## Dependencies
It requires standard C types such as `size_t` and uses Splint-style annotations in comments. Implementers normally include it after `util.h`.

## Integration Points
Both `yasm.c` and `vsyasm.c` define static `options[]` tables matching this structure. `other_option_handler` is the extension point for compatibility options such as NASM-style `-O`.

## Risks
Handlers receive mutable pointers into argument storage and may need to duplicate values if they outlive parsing. The API only supports required or absent parameters; optional parameters are implemented by handler-specific interpretation of attached command text rather than by the parser.

## Test/Build Signals
Compilation of `yasm-options.c`, `yasm.c`, and `vsyasm.c` validates API consistency. Runtime checks are visible through correct `--help` output and handler behavior for each table entry.
