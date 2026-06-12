# Research: sources/yasm/frontends/yasm/yasm.c

## Purpose
`yasm.c` is the main command-line assembler frontend. It parses normal Yasm/NASM-like options, supports preprocessing-only and Makefile dependency modes, loads libyasm modules, assembles one input file, and writes object/list/map output.

## Important APIs/Data Structures
Key globals track filenames, global symbol prefix/suffix, active architecture/parser/preprocessor/object/debug/list modules, `cur_arch`, `cur_preproc`, `cur_listfmt`, `preproc_only`, `force_strict`, dependency-generation flags, warning policy, error output, and diagnostic style. The `options[]` table maps short/long CLI options to handlers. `constcharparam` queues preprocessor options until the preprocessor exists.

## Control Flow
`main` initializes locale, libyasm hooks, BitVector, int/float subsystems, standard modules, parses options, handles special output, opens error output, defaults object format to `bin`, architecture to `x86`, parser to `nasm`, preprocessor to parser default, checks input, and either runs `do_preproc_only` or loads list/debug defaults and runs `do_assemble`. `do_preproc_only` creates a preprocessor and either emits preprocessed lines or dependency output. `do_assemble` derives output filename, creates architecture/object/preprocessor, applies macros and prefix/suffix settings, sets architecture variables, injects map directive support when available, parses/finalizes/optimizes/generates debug info, writes object/list/dependency output, reports diagnostics, and cleans up.

## Dependencies
It depends on libyasm core headers, `compat-queue.h`, `bitvect.h`, `yasm-options.h`, generated `license.c`, optional `yasm-plugin.h`, and many libyasm module APIs. Dependency output uses preprocessor included-file tracking.

## Integration Points
This file is the primary consumer of libyasm modules. It calls module loaders, parser `do_parse`, object finalization/optimization/output, debug and list format generation, warning/error hooks, include path APIs, and optional plugin loading. Build files generate `license.c` specifically for this source.

## Risks
Global state and `cleanup` assume a single input file per process. `check_errors` exits the process, so future reuse as a library entry point would require refactoring. Dependency generation and preprocessing share output filename logic with assembly and can create subtle differences. The map-file path uses a NASM directive lookup hack. Make dependency option spelling uses long option entries like `MD`, `MP`, and `MT`, so parser ordering matters.

## Test/Build Signals
Tests should cover `--help`, `--version`, `--license`, default `bin` output, `-f` object formats, invalid module names, `-e`/`-E`, `-M`, `--MD=file`, `--MP`, `--MT=target`, `--makedep-dos2unix-slash`, list/map outputs, `-X gnu/vc`, `-Werror`, prefix/suffix options, plugin loading in shared builds, and deletion of object output on assembly errors.
