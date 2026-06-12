# Research: sources/yasm/frontends/tasm/tasm.c

## Purpose
`tasm.c` is the program entry point for `ytasm`, a TASM-compatible frontend over libyasm. It parses TASM-style options, selects fixed x86/TASM parser defaults, assembles one input file, and emits object/listing/error output.

## Important APIs/Data Structures
Important globals include filename slots (`in_filename`, `obj_filename`, `list_filename`, `xref_filename`), module pointers (`cur_arch_module`, `cur_parser_module`, `cur_preproc_module`, `cur_objfmt_module`, `cur_dbgfmt_module`, `cur_listfmt_module`), `cur_arch`, `cur_preproc`, `cur_listfmt`, and option state such as `special_options`, `warning_error`, and `objfmt_keyword`. The `options[]` table maps slash options to handlers. `constcharparam` queues delayed preprocessor options using `STAILQ`.

## Control Flow
`main` initializes locale, libyasm error hooks, BitVector, int/float subsystems, and standard modules. It parses command-line arguments with `parse_cmdline`, handles help/version/license, opens an error file if requested, loads default object format `bin`, forces architecture `x86`, loads parser `tasm`, loads the parser default preprocessor, validates one input file, optionally loads NASM list format, defaults debug format to `null`, and calls `do_assemble`. `do_assemble` creates a line map, derives output filenames, creates the architecture and object, checks parser/preprocessor compatibility, creates and configures the preprocessor, sets x86 mode bits, parses/finalizes/optimizes/generates debug output, writes object bytes, optionally writes listing output, reports errors/warnings, and cleans up.

## Dependencies
It depends on `util.h`, libyasm public headers, `compat-queue.h`, `bitvect.h`, optional `libgen.h`, `tasm-options.h`, generated `license.c`, and optionally `yasm-plugin.h` for CMake shared builds.

## Integration Points
The file is linked by both CMake and Automake `ytasm` rules. It integrates directly with libyasm module loaders (`yasm_load_arch`, `yasm_load_parser`, `yasm_load_preproc`, `yasm_load_objfmt`, `yasm_load_dbgfmt`, `yasm_load_listfmt`), parser callbacks, object format output, list format output, and warning/error hooks.

## Risks
Many TASM compatibility options are parsed but ignored or only partially represented, which can surprise users expecting full TASM behavior. Prefix option matching makes option table order significant. The parser mutates command-line strings when splitting comma-separated filenames. `check_errors` exits from deep inside assembly flow, so resource cleanup must remain correct. Some state such as `segment_ordering`, `cross_reference`, and `valid_length` is stored but not visibly consumed in this file.

## Test/Build Signals
Build signals are successful `ytasm` compilation and generated `license.c`. Runtime tests should cover `/h`, `/version`, `/b` selecting `dosexe`, `/d` and `/i` preprocessor options, `/w0`, `/w+error`, listing generation, missing input errors, invalid machine/parser/preprocessor cases, and a TASM syntax source assembled to default `.obj`.
