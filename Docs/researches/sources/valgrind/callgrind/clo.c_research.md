# Research: sources/valgrind/callgrind/clo.c

## Purpose
This module parses Callgrind command-line options and maintains function-name pattern configuration for behavior such as skipping, dumping, zeroing, collection toggles, and context separation.

## Important APIs/Data Structures
It defines `fn_config` and compressed trie `config_node`, with root `fn_configs`. Public APIs are `CLG_(process_cmd_line_option)`, `CLG_(print_usage)`, `CLG_(print_debug_usage)`, `CLG_(set_clo_defaults)`, and `CLG_(update_fn_config)`.

## Control Flow
Function-specific options create or update trie leaves keyed by simple wildcard/prefix patterns. When a function node is first seen, `CLG_(update_fn_config)` walks matching trie paths and applies non-default fields. General option parsing updates `CLG_(clo)` directly or delegates cache-simulator options to `CLG_(cachesim).parse_opt`.

## Dependencies
It includes `config.h` and `global.h`, uses Valgrind command-line parsing macros, and integrates with Cachegrind-compatible simulation options.

## Integration Points
`fn.c` applies function configs to new functions. `callstack.c`, `bbcc.c`, `dump.c`, and event collection logic read the resulting command-line and per-function flags.

## Risks
The wildcard matcher is intentionally limited and trie splitting is subtle. Option aliases and compatibility paths must preserve existing user behavior. `--collect-systime=nsec` is rejected on Darwin.

## Test/Build Signals
Option parsing tests and profile behavior under `--fn-skip`, `--dump-before`, `--toggle-collect`, `--separate-callers`, cache simulation options, and defaults validate this module.
