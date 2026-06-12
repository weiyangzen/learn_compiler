# Research: sources/nasm/asm/nasm.c

## Purpose

`nasm.c` is the main program module for the NASM assembler. It owns process startup, command-line and response-file parsing, global assembler state initialization, output/debug backend selection, dependency/preprocess/normal assembly operating modes, multipass assembly orchestration, resource limit management, and final cleanup. It is the top-level coordinator that wires the preprocessor, parser, evaluator, assembler, output formats, listings, labels, diagnostics, and source tracking into one executable flow.

## Important APIs/data structures

- `main(int argc, char **argv)` initializes diagnostics, timestamps, CPU defaults, limits, include paths, labels, source tracking, pass state, offset tables, and forward-reference storage before selecting debug/output modes and dispatching the requested operation.
- `nasm_set_limit(const char *limit, const char *valstr)`, `nasm_get_limit(...)`, and `nasm_limit_name(...)` expose named execution limits such as pass count, macro expansion, expression evaluation depth, total lines, and `%rep` count. Values accept numeric forms plus reset/default/max aliases.
- `switch_segment(int32_t segment)` and `increment_offset(int64_t delta)` maintain the global `location`, `absolute`, and per-segment offset table.
- `assemble_file(const char *fname, struct strlist *depend_list)` runs the multi-pass assembly loop, resets pass-local state, reads preprocessed lines, handles bracket directives, parses instructions, tracks forward references, emits machine code, and detects non-converging offsets.
- `print_final_report(bool failure)` and `close_output(bool error)` report pass counts and close or remove output files.
- Important global state includes `ofmt`, `dfmt`, `cpu`, `cmd_cpu`, `optimizing`, `location`, `in_absolute`, `absolute`, `nasm_limit`, `depend_list`, `tasm_compatible_mode`, `_pass_type`, and `_passn`.
- `struct forwrefinfo` stores a source line and operand index for forward-reference hints across passes.
- `struct limit_info` maps each `enum nasm_limit` to CLI/help names, default values, maximum values, and help text.

## Control flow

Startup runs in two command-line passes. Pass 1 handles early options that affect backend selection, debug format, TASM mode, include path setup, limits, warnings, and operating mode. After selecting `dfmt`, initializing the preprocessor, and defining builtin macros, pass 2 handles input/output/listing files, preprocessor commands, warning options, and final argument validation.

The operating mode then branches:

- Dependency-only mode resets the preprocessor in `PP_DEPS` mode and drains `pp_getline()` only to collect include dependencies.
- Preprocess-only mode opens text output, emits `%line` directives as source locations change, writes each preprocessed line, then closes output.
- Normal mode opens the backend output file, initializes output/debug formats, calls `assemble_file()`, then performs backend cleanup, label cleanup, output flushing, and dependency emission.

`assemble_file()` advances `_pass_type` from first pass through optimization, stabilization, and final pass. Each pass resets defaults, CPU state, listings, absolute/location state, backend section state, offsets, forward-reference cursor, and preprocessor state. For each preprocessed line it enforces the global line limit, lets `process_directives()` handle assembler directives, otherwise calls `parse_line()`, applies forward-reference annotations, calls `process_insn()`, then frees extended operands with `cleanup_insn()`. After each pass it checks `global_offset_changed` to decide whether another optimization pass is needed or whether stalled pass/overall pass limits have been exceeded.

## Dependencies

This file includes and coordinates NASM subsystems: `nasmlib`, `nctype`, `error`, `saa`, `raa`, `floats`, `stdscan`, `insns`, `preproc`, `parser`, `eval`, `assemble`, `labels`, `outform`, `listing`, `iflag`, `quote`, and version metadata. It depends on backend vtables (`ofmt`, `dfmt`, `lfmt`), preprocessor functions (`pp_init`, `pp_reset`, `pp_getline`, `pp_cleanup_pass`, `pp_cleanup_session`), parser/assembler functions (`parse_line`, `process_insn`, `cleanup_insn`), source location tracking (`src_init`, `src_where`, `src_free`), and diagnostics (`nasm_error`, `nasm_warn`, fatal/nonfatal helpers).

## Integration points

- Preprocessor integration is centered on `preproc_init()`, `define_macros()`, `pp_include_path()`, `pp_pre_*()` command-line injections, and `pp_reset()` modes.
- Parser/assembler integration occurs in `assemble_file()` where each logical line becomes an `insn`, is annotated for forward references, and is passed to `process_insn()`.
- Output and debug backend integration uses `ofmt_find()`, `dfmt_find()`, `ofmt->init/reset/cleanup/section`, and `dfmt->init`.
- Listing integration opens and cleans up `lfmt` only on passes where list generation is active.
- Dependency generation records files in `depend_list` and writes Make-compatible output through POSIX or Watcom quoting modes.
- Pragmas and directives integrate indirectly through `process_directives()` and `nasm_set_limit()`, which `pragma.c` calls for `%pragma limit`.

## Risks

- The multi-pass loop depends on convergence of offsets and forward references. Recursive EQU definitions, macro abuse, or unstable instruction sizes can cause repeated optimization passes until stalled-pass or total-pass limits stop the run.
- Command-line parsing is deliberately split across two passes; changing which pass handles an option can break backend initialization order or preprocessor setup.
- Global state is broad and mutable, so new features must reset pass-local state carefully or risk cross-pass leakage.
- Dependency target/file ownership uses dynamically allocated and sometimes borrowed strings; changes should preserve current lifetime assumptions.
- Output files are removed on failure unless `--keep-all` is set; backend or close-path changes can affect user data safety.
- TASM compatibility mode changes character classification and preprocessor options before assembly; parser behavior also depends on the same global.

## Test/build signals

- Successful builds must compile this file with all referenced subsystem headers and backend vtables available.
- CLI smoke signals include `-h`, `-h all`, `-v`, `-f`, `-F`, `-M*`, `-E`, `-a`, `--limit-*`, and response-file handling.
- Assembly tests should exercise normal output, preprocess-only output with `%line`, dependency-only and combined dependency generation, listing generation, debug format selection, TASM mode, and error-file redirection.
- Multipass behavior is observable through `-Ov`/verbose pass reporting and through diagnostics for stalled passes, phase errors, input overwrite protection, and execution-limit enforcement.
